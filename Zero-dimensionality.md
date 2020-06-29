# What does it mean for a within- or across-group dimensionality to be zero?

## Zero within-group dimensionality
`fit_dlag.m` gives the option of fitting DLAG models for which one or more groups
has a within-group dimensionality of `0`. For example,
   ```matlab
   fit_dlag(runIdx, dat, 'xDims_within', {2, 0});
   ```
will fit a DLAG model in which group 1 has 2 within-group latents, and group 2
has 0 within-group latents. All parameters associated with group 2, such as 
`gamma_within{2}` or `eps_within{2}`, will be empty. The loading matrix, `C`, 
will not have any columns associated with within-group latents for group 2 
(since they don't exist).

This model assumes that there exists variance shared among observations in 
group 1 that is not shared among observations in group 2. In contrast, this
model assumes that all variance shared among observations in group 2 arises
through its interaction with group 1.

## Zero across-group dimensionality
`fit_dlag.m` and `fit_pcca.m` both give the option of fitting models with 
across-group dimensionality `0`. For example,
   ```matlab
   fit_dlag(runIdx, dat, 'xDims_across', 0, 'xDims_within', {2, 2});
   ```
will fit a DLAG model in which groups 1 and 2 each have 2 within-group latents,
but no across-group latents. All parameters associated with across-group
latents, such as `gamma_across`, `eps_across`, or `DelayMatrix`, will be empty.
The loading matrix, `C`, will not have any columns associated with 
across-group latents (since they don't exist).

Such a model is equivalent to fitting GPFA models to each group
independently. That is, groups are assumed to have no interaction. Similarly,
a zero across-group pCCA model is equivalent to independent Gaussian 
distributions (with full-rank covariance matrices) fit to each group 
independently.

## Zero dimensionality in orthonormalized model performance
Functions like `plotOrthPerfvsDim_dlag.m` and `getNumDim_dlag.m` can plot or
return dimensionalities of `0`, even for models with non-zero within- and 
across-group dimensionalities. In these contexts, the performance of a
zero-dimensional model describes the ability to explain observations using 
the mean parameter, `d`, alone. If `getNumDim_dlag.m` returns a dimensionality
of `0`, for example, then the latent variables for that particular DLAG 
model offer no (cross-validated) explanatory power above and beyond that
provided by the mean parameter alone.

### **NOTE:** DLAG models with all within- and across-group dimensionalities set to `0` will be ignored by `fit_dlag.m`.