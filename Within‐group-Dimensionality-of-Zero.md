# What does it mean for a within-group dimensionality to be zero?

`fit_dlag.m` gives the option of fitting DLAG models for which one or more groups
has a within-group dimensionality of `0`. For example,
   ```matlab
   fit_dlag(runIdx, dat, 'xDims_within', {2, 0});
   ```
will fit a DLAG model in which group 1 has 2 within-group latents, and group 2
has 0 within-group latents. This model assumes that there exists variance
shared among observations in group 1 that is not shared among observations in
group 2. In contrast, this model assumes that all variance shared among
observations in group 2 arises through its interaction with group 1. All
parameters associated with group 2, such as `gamma_within{2}` or `eps_within{2}`,
will be empty. The loading matrix, `C`, will not have any columns associated with
within-group latents for group 2 (since they don't exist).

NOTE: Zero **across-group** dimensionality is currently unsupported by `fit_dlag.m`.
However, zero across-group dimensionality can be explored in `fit_pcca.m`.
A zero across-group pCCA model is equivalent to two independent Gaussian distributions
fit to each group independently. A zero across-group DLAG model is equivalent to two
independent GPFA models fit to each group independently.