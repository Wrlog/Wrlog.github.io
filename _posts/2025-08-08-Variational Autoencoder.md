---
layout: post
title: "Variational Autoencoders for Missing-Value Imputation in Clinical Pharmacology Data"
categories: [Machine Learning, Pharmacometrics]
description: "Using variational autoencoders to impute missing covariates and lab values in clinical pharmacology datasets, and why the dosing forecast itself is a job for neural ODEs instead"
keywords: "Variational Autoencoder, VAE, Missing Data, Imputation, Multiple Imputation, MIWAE, MICE, Clinical Data, Neural ODE, Model-Informed Precision Dosing, MIPD"
date: 2025-08-08
---

## Introduction

These are notes on using variational autoencoders (VAEs) to fill in missing
values in clinical pharmacology datasets: baseline covariates, routine labs,
and the feature matrices that machine learning models are trained on.

An earlier version of this post pitched VAEs as a precision dosing tool. That
was the wrong job for them. Forecasting a patient's concentration or biomarker
trajectory under a candidate dose needs a model that knows about time and
dosing events, and that is what neural ODEs are for (there's a section on this
near the end). What a VAE does well is learn the joint structure of many
correlated variables, which is exactly what you need when some of those
variables are missing.

So the split in this post is:

- **VAE**: impute missing covariates and labs, with multiple draws so the
  uncertainty from imputation is carried forward.
- **Neural ODE**: forecast the individual trajectory and pick the dose.

## Why missing data matters here

Data from routine care is full of holes. In a pediatric inflammatory bowel
disease cohort, for example, albumin, CRP, ESR and fecal calprotectin are
measured when the clinician orders them, not on a schedule. Weight is missing
at some visits, and some baseline labs were never drawn.

The common quick fixes all have costs:

- **Complete-case analysis** drops every patient with any missing value. With
  20 variables that are each 5% missing, you lose around 64% of patients if
  the gaps are independent ($1 - 0.95^{20}$), and what remains is usually not a random subset.
- **Mean or median imputation** keeps everyone but shrinks variance and
  weakens correlations, so covariate effects are biased toward zero.
- **Last observation carried forward** assumes nothing changed between visits,
  which fails for exactly the labs that move with disease activity.

The standard baseline is multiple imputation by chained equations (MICE). A
VAE is an alternative that models all the variables jointly, through a shared
latent space, instead of one at a time.

### The missingness mechanism comes first

Before choosing any method, ask why the value is missing:

- **MCAR** (missing completely at random): a sample was lost or haemolysed.
  Nothing about the patient explains the gap.
- **MAR** (missing at random): missingness depends only on things you
  observed. Calprotectin is checked less often in patients whose clinical
  score is already in remission, for example.
- **MNAR** (missing not at random): missingness depends on the missing value
  itself. A lab isn't drawn because the clinician expects it to be normal.

A standard VAE imputer, like MICE, assumes MAR. Under MNAR every
imputation-based method is biased unless the missingness mechanism is
modelled explicitly (not-MIWAE, listed in the references, is one way to do
that with a VAE).

One case that looks like missing data but isn't: **drug concentrations below
the limit of quantification are censored, not missing**. You know the value is
below the LLOQ. Handle them in the likelihood (Beal's M3 method in NONMEM)
instead of imputing them.

## How a VAE imputes

### Setup

Let $x \in \mathbb{R}^p$ be one patient's vector of (standardized) variables,
and $m \in \lbrace 0,1 \rbrace^p$ the mask, where $m_j = 1$ if $x_j$ was observed. Split
$x$ into observed and missing parts, $x_{obs}$ and $x_{mis}$.

### Encoder

The encoder sees only the observed values, plus the mask so that it can tell
"missing" from "zero":

$$
q_\phi(z \mid x_{obs}) = \mathcal{N}\big(\mu_\phi(x \odot m,\ m),\ \sigma_\phi^2(x \odot m,\ m)\big)
$$

The latent vector $z$ summarizes the patient: whatever shared structure links
their albumin, CRP, weight, disease activity and so on.

### Decoder

The decoder maps $z$ back to a distribution over all $p$ variables, missing
ones included:

$$
p_\theta(x \mid z) = \prod_{j=1}^{p} \mathcal{N}\big(x_j \mid \mu_{\theta,j}(z),\ \sigma_{\theta,j}^2(z)\big)
$$

Continuous variables get a Gaussian here, after a log transform for skewed
labs like CRP and calprotectin. Binary and categorical variables need
Bernoulli or categorical outputs instead; HI-VAE is built for mixed types.

### Training only on what was observed

The trick is that the reconstruction term only counts entries that were
actually observed:

$$
\mathcal{L} = \mathbb{E}_{q_\phi(z \mid x_{obs})}\Big[\sum_{j:\,m_j = 1} \log p_\theta(x_j \mid z)\Big] - \beta \cdot D_{KL}\big(q_\phi(z \mid x_{obs}) \parallel p(z)\big)
$$

with prior $p(z) = \mathcal{N}(0, I)$. The model never gets a target for a
value nobody measured.

On its own, that objective doesn't force the encoder to cope with gaps,
because it always sees every observed value. So during training I also hide a
random share of the *observed* entries from the encoder, while still scoring
them in the loss. The model then learns to predict values it can't see, which
is exactly what it has to do at imputation time.

### Multiple imputation

To impute, encode the observed part, then sample:

$$
z^{(k)} \sim q_\phi(z \mid x_{obs}), \qquad x_{mis}^{(k)} \sim p_\theta(x_{mis} \mid z^{(k)}), \qquad k = 1, \dots, K
$$

Each draw gives a completed dataset, and observed values are never changed.
Fit the downstream model on each of the $K$ datasets and pool the results
with Rubin's rules. The spread across draws is the uncertainty that
single imputation hides.

These draws are approximate: they come from the encoder's posterior, not the
true conditional $p(x_{mis} \mid x_{obs})$. MIWAE improves on them with
importance weighting, and is worth using if calibration of the imputations
matters.

## Implementation

A minimal PyTorch version for continuous variables:

```python
import torch
import torch.nn as nn


class MaskedVAE(nn.Module):
    """VAE imputer for a standardized feature matrix with missing entries.

    x:    (n, p) features, standardized; missing entries can hold any value
    mask: (n, p) 1.0 where observed, 0.0 where missing
    """

    def __init__(self, p, latent_dim=4, hidden=64):
        super().__init__()
        self.latent_dim = latent_dim
        # Encoder sees the zeroed-out features and the mask
        self.encoder = nn.Sequential(
            nn.Linear(2 * p, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
            nn.Linear(hidden, 2 * latent_dim),  # mean and log-variance of z
        )
        # Decoder gives a mean and log-variance for every feature
        self.decoder = nn.Sequential(
            nn.Linear(latent_dim, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
            nn.Linear(hidden, 2 * p),
        )

    def encode(self, x, mask):
        h = self.encoder(torch.cat([x * mask, mask], dim=1))
        return h[:, :self.latent_dim], h[:, self.latent_dim:]

    def decode(self, z):
        h = self.decoder(z)
        p = h.shape[1] // 2
        return h[:, :p], h[:, p:]

    def forward(self, x, mask):
        mu, logvar = self.encode(x, mask)
        z = mu + torch.randn_like(mu) * torch.exp(0.5 * logvar)
        x_mu, x_logvar = self.decode(z)
        return x_mu, x_logvar, mu, logvar


def masked_loss(x, mask, x_mu, x_logvar, mu, logvar, beta=1.0):
    # Gaussian negative log-likelihood, counted only where x was observed.
    # Both terms sum over features and average over patients, so beta means
    # the same thing whatever the batch size or number of variables.
    nll = 0.5 * (x_logvar + (x - x_mu) ** 2 / x_logvar.exp())
    recon = (nll * mask).sum(dim=1).mean()
    kl = (-0.5 * (1 + logvar - mu.pow(2) - logvar.exp()).sum(dim=1)).mean()
    return recon + beta * kl


def train(model, x, mask, epochs=2000, hide_rate=0.2, lr=1e-3):
    x = torch.nan_to_num(x)  # NaNs would poison the loss even when masked
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    model.train()
    for _ in range(epochs):
        # Hide a random share of the observed entries from the encoder but
        # still score them: this is what teaches the model to fill gaps.
        seen = mask * (torch.rand_like(mask) > hide_rate).float()
        x_mu, x_logvar, mu, logvar = model(x, seen)
        loss = masked_loss(x, mask, x_mu, x_logvar, mu, logvar)
        opt.zero_grad()
        loss.backward()
        opt.step()
    return model


@torch.no_grad()
def impute(model, x, mask, n_imputations=20):
    """Return n_imputations completed copies of x. Observed values are kept."""
    x = torch.nan_to_num(x)
    model.eval()
    mu, logvar = model.encode(x, mask)
    completed = []
    for _ in range(n_imputations):
        z = mu + torch.randn_like(mu) * torch.exp(0.5 * logvar)
        x_mu, x_logvar = model.decode(z)
        x_draw = x_mu + torch.randn_like(x_mu) * torch.exp(0.5 * x_logvar)
        completed.append(torch.where(mask.bool(), x, x_draw))
    return completed
```

Some practical notes:

- Standardize with the mean and SD of the observed values *in the training
  fold*, and back-transform the imputations afterwards (including undoing any
  log transform).
- Full-batch training as above is fine for a few hundred patients. Use
  mini-batches for anything larger.
- Keep the latent dimension small. With 10 to 30 clinical variables, 2 to 8
  is plenty, and a large latent space with little data just memorizes.

## Where imputation fits in PK work

**Don't impute the dependent variable in a population PK model.** Nonlinear
mixed-effects estimation was built for sparse, unbalanced data: a
concentration that wasn't sampled just isn't a row in the dataset. Imputing
it adds fake information.

**Covariates for population PK.** A missing baseline albumin or weight is a
real problem, because NONMEM needs a value on every record. Multiple
imputation and refitting the model on each completed dataset is the
principled route. At minimum, compare the covariate estimates with and
without imputation as a sensitivity analysis.

**Feature matrices for machine learning.** Most models need a complete matrix
(gradient boosting libraries such as XGBoost are an exception and handle
missing values natively). Here the main pitfall is leakage: fit the imputer
inside each cross-validation fold, on training patients only, and apply it to
the held-out fold.

**Labs repeated over time.** A plain VAE treats each row independently. For
longitudinal labs, either add time and visit features to each row, or use a
model built for sequences, such as GP-VAE or the neural ODE below.

## Checking the imputations

1. **Mask and recover.** In a held-out fold, hide 10 to 20% of the observed
   entries, impute them, and compare against the truth (RMSE on the
   standardized scale). Compare with mean imputation, MICE and missForest.
   Remember that this hides values completely at random, which is kinder than
   the real missingness mechanism.
2. **Distributions.** Imputed values should look like plausible observed
   values, conditional on the other variables. If every draw collapses onto
   the mean, the decoder variance has shrunk and the multiple imputations are
   no better than one.
3. **Downstream effect.** This is the check that matters. Does the covariate
   estimate, the remission prediction or the dose recommendation change
   between imputation methods? If it doesn't, use the simplest method.

To be honest about where VAEs win: on a small tabular clinical dataset (a few
hundred patients, a dozen or two variables), MICE and missForest are often
just as accurate, and much easier to explain. A VAE pays off when there are
many correlated variables and enough patients to learn their structure:
large lab panels, omics, or several cohorts pooled together.

| Method | Uncertainty | Nonlinear relations | Small data | Notes |
|--------|-------------|---------------------|------------|-------|
| Mean / median | None | No | Fine | Shrinks variance and correlations |
| LOCF | None | No | Fine | Assumes nothing changed between visits |
| MICE | Yes (multiple draws) | Only if specified | Good | The standard baseline |
| missForest | No (single fill) | Yes | Good | Strong accuracy on tabular data |
| VAE / MIWAE | Yes (multiple draws) | Yes | Weak | Best with many variables and many patients |

## The dosing forecast is a job for neural ODEs

Precision dosing asks a different question: given this patient's sparse
levels so far, what will their concentration or biomarker do under each
candidate dose, and which dose hits the target? Answering it needs a model
that:

- predicts at any time point, not just a fixed grid,
- handles doses as events that happen at specific times,
- and extrapolates sensibly to a dose the patient hasn't had.

A VAE with a fixed-grid decoder can't do any of these. It outputs a vector of
values at training time points, and it doesn't know that the concentration at
$t + \Delta t$ follows from the concentration at $t$. A neural ODE keeps that
time structure and only learns the dynamics:

$$
\frac{d\mathbf{h}}{dt} = f_\theta(\mathbf{h}, t, \text{covariates}), \qquad C(t) = g(\mathbf{h}(t))
$$

In a latent neural ODE, an encoder runs over the patient's observed levels
(at whatever times they were taken) and produces the initial latent state.
The ODE is integrated forward with an ordinary solver, and doses enter as
jumps in the latent state at the times they were given. To choose a dose,
integrate forward under each candidate regimen and pick the one closest to the
target:

$$
\text{Dose}_{i}^{*} = \arg\min_{\text{Dose}} \big|\,\text{Target} - C_i(t;\ \text{Dose})\,\big|
$$

My [latent-ode](https://github.com/Wrlog/latent-ode) project tries this on
simulated data where the true model is known ([results
dashboard](https://wrlog.github.io/latent-ode/)). It matches population PK with
no levels, falls behind a MAP Bayesian popPK comparator once levels are
available, and does better when clearance changes partway through treatment,
which a constant-clearance popPK model can't follow. That's roughly what to
expect: a properly specified population PK model is still the baseline to
beat, and a neural ODE earns its place where the mechanism is partly unknown
or changes over time. A hybrid, with the known compartments written down and
only the uncertain term (say, a time-varying clearance) learned, is where I'd
start.

## Putting the two together

The pieces fit into one pipeline:

1. The VAE imputes missing covariates and labs, producing $K$ completed
   datasets.
2. The neural ODE (or population PK model) is fitted or run on each one and
   forecasts the patient's trajectory under each candidate dose.
3. The $K$ dose recommendations are pooled. If they disagree a lot, the
   missing data matters for this patient, and drawing the missing lab is
   worth more than any model.

| Job | Tool | Why |
|-----|------|-----|
| Fill missing covariates and labs | VAE (or MICE) | Learns the joint structure of many variables, with multiple draws |
| Forecast concentration or biomarker over time | Neural ODE or population PK | Continuous time, dosing events, extrapolation |
| Choose the dose | Forecast model plus a target | Integrate forward under each candidate regimen |

## Summary

VAEs are a good tool for imputing missing covariates and lab values,
especially with many correlated variables, and their multiple draws carry
imputation uncertainty into whatever comes next. They aren't a precision
dosing model. For forecasting the individual trajectory and choosing a dose,
a neural ODE, ideally a hybrid with known mechanism, or a well-specified
population PK model is the right tool.

## References

- Kingma DP, Welling M. Auto-encoding variational Bayes. ICLR 2014.
- Rubin DB. *Multiple Imputation for Nonresponse in Surveys*. Wiley, 1987.
- van Buuren S, Groothuis-Oudshoorn K. mice: Multivariate imputation by
  chained equations in R. *J Stat Softw* 2011;45(3).
- Stekhoven DJ, Bühlmann P. MissForest: non-parametric missing value
  imputation for mixed-type data. *Bioinformatics* 2012;28(1):112–118.
- Mattei PA, Frellsen J. MIWAE: Deep generative modelling and imputation of
  incomplete data sets. ICML 2019.
- Nazábal A, Olmos PM, Ghahramani Z, Valera I. Handling incomplete
  heterogeneous data using VAEs. *Pattern Recognition* 2020;107:107501.
- Ipsen NB, Mattei PA, Frellsen J. not-MIWAE: Deep generative modelling with
  missing not at random data. ICLR 2021.
- Fortuin V, Baranchuk D, Rätsch G, Mandt S. GP-VAE: Deep probabilistic time
  series imputation. AISTATS 2020.
- Beal SL. Ways to fit a PK model with some data below the quantification
  limit. *J Pharmacokinet Pharmacodyn* 2001;28(5):481–504.
- Chen RTQ, Rubanova Y, Bettencourt J, Duvenaud D. Neural ordinary
  differential equations. NeurIPS 2018.
- Rubanova Y, Chen RTQ, Duvenaud D. Latent ODEs for irregularly-sampled time
  series. NeurIPS 2019.
