# Notes on cross-validation

## The Basics

DLAG has `1+numGroups` hyperparameters, where `numGroups` is the number of groups
(areas) in the data: `xDim_across`, the number of across-group latent states; and
`xDim_within = [xDim_within(1) ... xDim_within(numGroups)]`, the number of
within-group latent states for each group.

### Specifying models with the `xDims_across` and `xDims_within` options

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

### Specifying models with the `xDims_grid` option
One can also specify combinations of within- and across-group dimensionalities explicitly
with the `xDims_grid` option. For example, 
```matlab
    fit_dlag(runIdx, dat, 'xDims_grid', [1 2 3; 4 5 6]);
```
will fit two models. The first model will have `xDim_across = 1`, `xDim_within(1) = 2`, 
and `xDim_within(2) = 3`. The second model will have `xDim_across = 4`, 
`xDim_within(1) = 5`, and `xDim_within(2) = 6`. So, each row of `xDims_grid` gives the
dimensionalities for a model: the first column specifies `xDim_across`, and the remaining
columns specify `xDim_within`. Specifying `xDims_grid` will override any input to the 
`xDims_across` and `xDims_within` options.

### Setting the number of cross-validation folds
Finally, the number of cross-validation folds can be specified with the `numFolds` 
argument. Running
```matlab
    fit_dlag(runIdx, dat, 'numFolds', 4, 'xDims_across', 1:3, 'xDims_within', {1:3, 1:3});
```
will fit 3x3x3x5=135 models: 27 combinations of within- and across-group dimensionalities,
each fit to 4 cross-validation folds and once to all of the data together. Setting
`numFolds` to `0` will avoid cross-validation: models will be fit only to all of the data
together.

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

## Scaling the cross-validation process

Brute force grid search over optimal within- and across-group state
dimensionalities can quickly get out of hand, in terms of scale. For example,
```matlab
    fit_dlag(runIdx, dat, 'numFolds', 4, 'xDims_across', 1:5, 'xDims_within', {1:5, 1:5});
```
will attempt to fit 5x5x5x5=625 DLAG models, for every possible combination of
within- and across-group dimensionalities, on 4 folds + all data together. 

Full grid search might be the ideal model selection strategy, but given finite 
time and computational resources, more scalable model selection approaches are needed.
Below are suggestions for improving scalability.

### Pre-DLAG: Static and/or single-area methods (strongly recommended)

To bound the search range over DLAG across- and within-group dimensionalities, one
can first apply statics and/or single-area dimensionality reduction methods to 
the data. These methods are relatively fast, and in practice, will provide
estimates of data dimensionality similar to those given by DLAG.

For example, one can apply pCCA first, and cross-validate to find the optimal pCCA 
latent dimensionality (see `example_pcca.m` and/or `example_dlag.m`).  If the
optimal pCCA model has 5 latent dimensions, one could limit the DLAG search range
to models with, say, 3-8 across-group dimensions.

Applying pCCA first (or any related static method) is also important
to establish that there is any significant interaction between groups
in the first place. If pCCA cross-validation returns 0 latent dimensions,
then there is no significant interaction, and there is no need to spend
time fitting insignificant DLAG models.

Next, one can apply factor analysis (FA) or GPFA to each group separately.
These single-area methods will give a rough upper bound on the combined
within- and across-group dimensionality for each group.

### Decoupled searches over across- and within-group dimensionalities (less recommended)

During DLAG model selection, the search over within- and across-group 
dimensionalities can be largely decoupled (see the referenced
paper for an explanation why) using the following approach: 
1) Fix DLAG within-group dimensionalities to values larger than might be
       needed (based on application of static and/or single-area methods). 
       Then sweep over the range of across-group dimensionalitied. So long as
       *at least* as many within-group dimensions are used as needed to capture
       within-group shared variance over time, across-group latents will be
       correctly identified. Hence the optimal across-group dimensionality can
       be identified, largely decoupled from the search for the optimal
       within-group dimensionalities. If within-group states are not interesting
       for your application, then you can even stop at this point.

2) Once the optimal across-group dimensionality is determined, one can
       fix the across-group dimensionality at this optimal value, and then
       sweep over within-group dimensionalities independently. Hold the other
       within-group dimensionalities fixed (at either larger-than-needed values
       or their optimal values).

Steps (1) and (2) can be carried out automatically using the helper function `leanCrossVal_dlag.m`.
Whereas 
```matlab
    fit_dlag(runIdx, dat, 'numFolds', 4, 'xDims_across', 1:5, 'xDims_within', {1:5, 1:5});
```
will attempt to fit 5x5x5x5=625 DLAG models, 
```matlab
    leanCrossVal_dlag(runIdx, dat, 'numFolds', 4, 'xDims_across', 1:5, 'xDims_within', {1:5, 1:5});
```
will attempt to fit (5+5+5)x5=75 DLAG models. Thus, this approach scales additively with the number
of candidate models, rather than multiplicatively.

### Selection based on orthonormalized DLAG model performance (strongly recommended)
Fit a DLAG model with more within- and across-group dimensions than you
       think might be needed (based on application of static and/or single-area methods). Then,
       orthonormalize trajectories according to different objectives. This
       codepack provides a number of functions to help with this process (and
       see `example_dlag.m`):

   - `pairwise_regress_dlag.m` predicts the activity in one group given the
         activity in another group. The metrics R2orth or MSEorth (these metrics
         are also computed during cross-validation) can give an estimate for the
         number across-group dimensions, regardless of the number of
         within-group dimensions included in the model.

### Fixing delays at 0 (less recommended)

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

### Additional performance metrics as safeguards