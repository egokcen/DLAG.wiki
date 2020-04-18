# What does the warning about private noise mean?

The private noise variance (or uniqueness, in Factor Analysis [FA] speak) for
one or more units may be driven to zero.

There are three possible causes:

### 1) Crosstalk between electrodes.  
   This can lead to different units having the same (or nearly the same) activity on each trial.

   **Solution:** Remove units affected by crosstalk from `'dat'`.

### 2) The state dimensionality (xDim_across or xDim_within) is too large.

   The extra dimensions in the latent space may be dedicated to explaining
   particular units perfectly, thus giving zero private noise for
   those units.

   **Solution:** Reduce '`xDim_across'` or `'xDim_within'`, optional arguments to
   `fit_dlag.m`.

### 3) You have encountered a Heywood case.  

   It's an issue with
   maximum-likelihood parameter learning, whereby more likelihood
   can be gained by setting a private noise to 0 than by finding a
   compromise.  This is a corner case of FA that has been known
   since the 1930's.  Various Bayesian FA models have been proposed,
   but here we simply set a minimum private noise variance for each
   unit as a percentage of its raw data variance.  This problem can
   also arise in GPFA and DLAG, but is less common because of the GP
   smoothing.

   **Two possible solutions:**
   1) Do nothing.  The private variance is automatically capped at
      some minimum non-zero value.
   2) Remove the offending unit from `'dat'`.

   For more about Heywood cases, see:

   "Bayesian Estimation in Unrestricted Factor Analysis: A Treatment
   for Heywood Cases"
   J. K. Martin and R. P. McDonald.
   Psychometrika, 40, 4, 505-17, Dec 1975.