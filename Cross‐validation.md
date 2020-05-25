# Notes on cross-validation

## The Basics

DLAG has `1+numGroups` hyperparameters, where `numGroups` is the number of groups
(areas) in the data: `xDim_across`, the number of across-group latent states; and
`xDim_within = [xDim_within(1) ... xDim_within(numGroups)]`, the number of
within-group latent states for each group.

To fit multiple models, each with different across-group dimensionalities,
set the `'xDims_across'` optional argument in `fit_dlag.m` to a list of desired
values. For example, to fit models with across-group dimensionalities 1, 2,
and 3, run
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', 1:3);
```
Or to fit models with across-group dimensionalities 2, 5, and 6, run
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', [2 5 6]);
```
To fit multiple models, each with different within-group dimensionalities,
set the `'xDims_within'` optional argument in `fit_dlag.m`. `'xDims_within'` can
be specified in two formats:

  - First, suppose we wish to fit a DLAG model with
    two groups. For group 1, we want models with within-group dimensionalities
    1, 2, and 3. And for group 2, we want models with within-group
    dimensionalities 3, 4, and 5. Then we could run

    `fit_dlag(runIdx, dat, 'xDims_within', {1:3, 3:5});`

    In this case, `'xDims_within'` is a (1 x `numGroups`) cell array, where each
    element is a list of desired within-group dimensionalities for the
    corresponding group. 3x3=9 sets of models will be fitted, with every
    possible combination of within-group dimensionalities.

  - Second, suppose we want to sweep over within-group dimensionalities, but we
    want every group to have the same number of within-group dimensionalities.
    Then we could run

    `fit_dlag(runIdx, dat, 'xDims_within', {1:3});`

    In this case, `'xDims_within'` contains only one element. Then, we will fit
    three sets of models -- i.e., models where all within-group dimensionalities
    are 1, where all within-group dimensionalities are 2, and where all
    within-group dimensionalities are 3.

Putting these examples on `'xDims_across'` and `'xDims_within'` together, running
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', 1:3, 'xDims_within', {1:3, 1:3});
```
will fit 3x3x3=27 models, with all possible combinations of within- and
across-group dimensionalities. On the other hand, running
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', 1:3, 'xDims_within', {1:3});
```
will fit 3x3=9 models, where all models are constrained to have the same number
of within-group dimensions for all groups.

## Underdetermined Models

`fit_dlag.m` will NOT train models for which the combined within- and across-group
state dimensionalities is greater than the number of observed features
(neurons). For example, suppose a dataset consists of two groups, each with
`10` observed features. If the user runs
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', 1:6, 'xDims_within', {1:5});
```
then models for which `xDim_across = 6` and `xDim_within(i) = 5` will be ignored.
The combined state dimensionality would be `11`, which is greater than `10`. Such
models are underdetermined and ill-defined. All other models will be fit
normally.

## Streamlining the cross-validation process

Brute force grid search over optimal within- and across-group state
dimensionalities can quickly get out of hand, in terms of scale. For example,
```matlab
    fit_dlag(runIdx, dat, 'xDims_across', 1:5, 'xDims_within', {1:5, 1:5});
```
will attempt to fit 5x5x5=125 DLAG models, for every possible combination of
within- and across-group dimensionalities. Thankfully, the search over within-
and across-group dimensionalities can be largely decoupled (see the referenced
paper for an explanation why). And one can narrow the range of potential
optimal models by several approaches. Here are some suggestions (not
necessarily in order):

1) Apply pCCA first, and cross-validate to find the optimal pCCA latent
       dimensionality (see `example_pcca.m` and/or `example_dlag.m`). pCCA is
       relatively fast, and in practice, the estimates for across-group
       dimensionality are similar for pCCA and DLAG. So, for example, if the
       optimal pCCA model has 5 latent dimensions, one could limit the DLAG
       search range to models with, say, 3-8 across-group dimensions.

   Applying pCCA first (or any related static method) is also important
       to establish that there is any significant interaction between groups
       in the first place. If pCCA cross-validation returns 0 latent dimensions,
       then there is no significant interaction, and there is no need to spend
       time fitting insignificant DLAG models.

2) Apply factor analysis (FA) or GPFA to each group separately. These
       single-area methods will give a rough upper bound on the combined
       within- and across-group dimensionality for each group.

3) Fit a DLAG model with more within- and across-group dimensions than you
       think might be needed (based on the above suggestions). Then,
       orthonormalize trajectories according to different objectives. This
       codepack provides a number of functions to help with this process (and
       see `example_dlag.m`):

   - `predictiveProjection_dlag.m` orthonormalizes and orders across-group
         latent trajectories according to across-group predictive power. These
         "predictive" latents correspond to the inferences behind R2orth
         or MSEorth in pairwise_regress_dlag.m described above.
         Visualization can provide clues as to the number of significant
         across-group latents.

   - `orthonormalizeWithinGroups.m` orthonormalizes and orders latents
         according to shared variance explained within each area.
         Visualization can provide clues as to the number of significant
         within- and/or across-group latents.

   - `findSharedDimCutoff.m` finds (for a given DLAG model):

      - the minimum number of across-group dimensions needed to explain
            a certain percentage (e.g., 95%) of across-group shared variance.
           
      - the minimum number of within-group dimensions needed to explain
             a certain percentage (e.g., 95%) of within-group shared variance,
             for each group individually.

      These values are analogous to 'd_shared', as described in
         “Scaling properties of dimensionality reduction for neural populations
         and network models”
         by R. C. Williamson, et al., PLoS Comput Biol, 2016.

   - `pairwise_regress_dlag.m` predicts the activity in one group given the
         activity in another group. The metrics R2orth or MSEorth (these metrics
         are also computed during cross-validation) can give an estimate for the
         number across-group dimensions, regardless of the number of
         within-group dimensions included in the model.

4) Fix DLAG within-group dimensionalities to values larger than might be
       needed (based on the above suggestions). Then sweep over the range of
       across-group dimensionalities based on suggestion 1. So long as
       *at least* as many within-group dimensions are used as needed to capture
       within-group shared variance over time, across-group latents will be
       correctly identified. Hence the optimal across-group dimensionality can
       be identified, largely decoupled from the search for the optimal
       within-group dimensionalities. If within-group states are not interesting
       for your application, then you can even stop at this point.

5) Once the optimal across-group dimensionality is determined, one can
       fix the across-group dimensionality at this optimal value, and then
       sweep over within-group dimensionalities independently (around
       smaller ranges narrowed by suggestions 2 and/or 3). Hold the other
       within-group dimensionalities fixed (at either larger-than-needed values
       or their optimal values).

Steps (4) and (5) can be carried out automatically using the helper function `leanCrossVal_dlag.m`

Throughout cross-validation, many candidate models will inevitably find
spurious across-group signals. In these cases, it can take many EM iterations
for delays to converge, with little benefit. Thus, fixing delays at `0` (see
the explanation of `'learnDelays'` in **Fitting Options**) can provide run time benefits during
cross-validation. After an optimal model is identified in this manner, sweep
over a small range of across-group dimensionalities around the optimal point,
but allow delays to be learned. To provide further speed up, you can initialize
these models with the parameters of their zero-delay counterparts (see
explanation of `'init_method'` **Fitting Options**).

(Aside: Assuming delays are truly present, zero-delay models might require
more across-group latent variables to explain the data than their delayed
counterparts. Hence the need to sweep over a small range around the optimal
zero-delay model.)