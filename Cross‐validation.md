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

To avoid fitting a DLAG model to all train data, set the `fitAll` option to `false`:
```matlab
    fit_dlag(runIdx, dat, 'numFolds', 4, 'xDims_across', 1:3, 'xDims_within', {1:3, 1:3}, 'fitAll', false);
```
Now, only 3x3x3x4=108 models will be fit. Then, one need only go back and fit the optimal
model to all train data, if desired.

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
can first apply static and/or single-area dimensionality reduction methods to 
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

## Safeguards against cross-validation pitfalls
There are two sets of cross-validation-related statistical issues that we 
need to safeguard against. The first is independent of the use of heuristics,
while the second is exacerbated by their use.

1) **High-variance estimates of dimensionality from cross-validated performance.**
This issue is not unique to DLAG, and in fact affects several probabilistic dimensionality
reduction methods, including FA (cf. Williamson et al., 2016) and GPFA, which rely
on cross-validated log-likelihood for model selection. To guard against this issue,
this codepack computes cross-validated variance explained and mean-squared reconstruction
error, in addition to log-likelihood. Selecting the number of dimensions based on these
additional metrics reduces variance in dimensionality estimates, at the cost of biasing
estimates toward smaller dimensionalities.

2) **Misclassification of within-group latents as across-group latents.**
Sub-optimal models, particularly those that are unable to fully capture within-group
shared variance, risk using across-group dimensions to explain activity that is, in actuality,
within-group activity. Adopting one or more of the above heuristics in place of full grid search,
while producing significant savings in computation and time, result in increased risk of running
into this pitfall. Unfortunately, joint log-likelihood alone is not enough to 
diagnose when such misclassification occurs: joint log-likelihood can still exhibit improved
performance, even when across-group dimensions that continue to be added are misclassified.
To guard against this issue, this codepack computes marginal and conditional performance
metrics, in addition to joint metrics. These additional metrics are robust to model 
misspecification. Marginal performance metrics include log-likelihood,
variance explained, and mean-squared reconstruction error for each group individually. 
While the joint performance might improve as misclassified latents are added to the model,
the marginal (individual-group) performance will not improve for all groups. Conditional
performance metrics are defined as the ability to predict one group's activity, conditioned
only on the activity in *another* group. These metrics will only improve as the dimensions
that are added are truly across-group.

All of these metrics are on display in `plotPerfvsDim_dlag.m`, `plotOrthPerfvsDim_dlag.m`,
and `getNumDim_dlag.m`, and are computed automatically when the user performs cross-validation
via `fit_dlag.m` or `leanCrossVal_dlag.m`.