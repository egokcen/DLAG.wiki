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
We therefore recommend the following streamlined approach (for two groups):


1. Apply factor analysis (FA) to each group separately, and use cross-validation to
identify optimal FA dimensionalities for each group. See `example_dlag.m` and 
`example_fa.m` for demonstrations on how to use FA in this manner. 
2. Cross-validate candidate DLAG models such that the within- and across-group
dimensionalities for each group are constrained to add up to the corresponding
FA estimates. This approach collapses the model search space to one effective
hyperparameter, greatly reducing the number of models that need to be considered.
3. Limit the number of EM iterations with the `maxIters` optional argument.
While limiting `maxIters` during fitting does affect the final DLAG parameter
estimates (e.g., delays), we find that, in practice, cross-validation remains reliable.

Putting these points together, one might run something like:
```matlab
    xDims_grid = construct_xDimsGrid(xDim_total_fa);
    fit_dlag(runIdx, dat, 'numFolds', numFolds, 'xDims_grid', xDims_grid, 'maxIters', 1000, 'fitAll', false);
```
where `xDim_total_fa` is an array of the FA dimensionality estimates for each group, and
`construct_xDimsGrid()` is a helper function to construct a list of valid DLAG 
models that satisfy the dimensionality constraints described above. 
Under this streamlined approach, only `(min(xDim_total_fa)+1)*numFolds` need to be
fitted (including a model with 0-across-group dimensionality).
The model with optimal dimensionalities should later be fit to full EM convergence.

See `example_dlag.m` for a detailed demonstration.