# Are there knobs to turn when fitting DLAG?

For those who have used the Yu Lab's implementation of GPFA and/or TD-GPFA, many of the knobs described here should be familiar. These common knobs are originally described in the repo noted in README.md, and we reproduce their descriptions here, for completeness. There are a few additional knobs unique to DLAG, also described here.

## Knobs in the preprocessing of data

### 1) Data format (continuous-valued or spiking data) (`'datFormat'`)

   The user has the option of inputting continuous-valued data:
   ```matlab
   result = fit_dlag(runIdx, dat, 'datFormat', 'seq');
   ```
   or spikes in 1ms time bins:

   ```matlab
   result = fit_dlag(runIdx, dat, 'datFormat', 'spikes');
   ```

   Continuous-valued data can be data of any modality that the user has already
   preprocessed. Spiking data will be further preprocessed and converted to
   binned spike counts.

### 2) Segment length (`'segLength'`)

   Like GPFA, the time required for fitting a DLAG model scales roughly with
   `T^3`, where `T` is the number of timesteps in the longest trial.
   When different trials have the same number of timesteps, expensive
   computations can be reused. This provides motivation for having a
   small number of unique trial lengths in the dataset, as well as
   having those unique trial lengths be small.

   To speed up DLAG model fitting (by roughly 1.5 orders of
   magnitude), we first segment the trials into many segments of the
   same length (`'segLength'`). The DLAG model parameters are fit
   using those segments.  We then take those fitted parameters and
   the original (non-segmented) trials to extract full-length neural
   trajectories. All of this is done automatically in the code pack,
   but one knob the user can adjust is `'segLength'`, which can be
   passed as an optional argument into `fit_dlag`:

   ```matlab
   result = fit_dlag(runIdx, dat, 'segLength', 50);
   ```

   Note that the optional argument (in this case, 50) is the number of
   timesteps, not units of time (e.g., the number of ms). If the optional
   argument is not passed in, `fit_dlag.m` will use a default of 20
   timesteps, which we found to be a reasonable value for various
   datasets. Segmenting can be turned off by setting `'segLength'` to `Inf`,
   in which case the original (non-segmented) trials will be used for model
   fitting.

   The choice of `'segLength'` should be guided by the following two
   considerations:

   a) Capturing longer timescales and/or delays

   In general, choosing a shorter `'segLength'` gives faster DLAG model
   fitting.  However, `'segLength'` should not be made so small that
   DLAG cannot find the longer timescales and/or delays, whose adverse
   effect can be quantified by evaluating cross-validated performance.
   Thus, one should typically choose as large of a `'segLength'` as
   possible, as long as the run time is acceptable.  From our
   experience, the performance penalty due to segmenting is small and
   the run time gains are huge.

   b) Minimizing overlap

   The segmentation is performed with overlap, where the overlap is
   randomly distributed within a trial. There is always one segment
   that starts at the first timestep and another segment that ends at
   the last timestep.  Take, for example, a trial with 55 timesteps
   and `'segLength'=50`.  There will be two segments, each 50 timesteps
   long, but 45 timesteps of overlap.  The overlap creates extra work
   for the fitting algorithm (i.e., it slows down the algorithm) and
   over-represents the central portion of trials (which may mean
   higher cross-validated prediction error). Thus, one should
   typically choose a `'segLength'` that minimizes the amount of
   overlap in view of the distribution of original trial lengths.

### 3) Sample period or spike bin width (`'binWidth'`)
   ```matlab
   result = fit_dlag(runIdx, dat, 'binWidth', 20);
   ```

   For continuous-valued data, the `'binWidth'` argument specifies the sample
   period at which the input data samples were acquired, or the bin width used
   to count spikes. `'binWidth'` can be in any unit of time, but be consistent for
   all temporal arguments. The precision at which timescales and delays can be
   resolved will depend on the inherent temporal resolution of the recording
   technique, as well as the sample period at which data was collected, or bin
   width used to count spikes (see below for more on spike count bin width).

   For spiking data, spikes are counted in non-overlapping bins. The bin width
   (in ms) is thus also the time between adjacent timesteps.

   There are two advantages to using a larger bin width:

   - A larger bin width means larger spike counts. The larger the
     counts are, the better the square-root transform stabilizes the
     variance of Poisson-distributed counts (see Kihlberg et al.,
     1972). Recall that all methods here assume stationary observation noise.
     Using a larger bin width is particularly important when firing rates are
     low across the neural population.

   - A larger bin width also means fewer timesteps in each trial. This
     makes the code run faster. Furthermore, a smaller `'segLength'`
     (measured in number of timesteps) can be used to cover the same
     amount of absolute time. Running time scales roughly with
     `segLength^3`, subject to issues of overlap discussed above.

     The drawback of a larger bin width is less temporal resolution.  We
     recommend using the largest bin width possible that still gives
     reasonable temporal resolution. We typically use `'binWidth'`
     values of 20, 50, or 100 msec. The default `'binWidth'` is 20ms.

## Knobs in initialization of the fitting procedure

### 1) Initialization method (`‘init_method’`)

   The EM algorithm for fitting DLAG can be initialized in two ways:

   - `‘pCCA’`  -  parameters are initialized using probabilistic canonical
                correlation analysis (pCCA), described in (Bach & Jordan, 2005).
                This is the default option.

   - `‘params’`- parameters are initialized to a particular realization of DLAG
                model parameters. For example, one may wish to continue training
                a DLAG model for which training was cut short, or performed
                in a different context. In this case, specify the additional
                optional argument `'initParams'`:

   ```matlab
   fit_dlag(runIdx, dat, 'init_method', 'params', 'initParams', params);
   ```

### 2) Initial Gaussian process parameters

   If `'init_method'` is set to `'pCCA'`, then the following arguments are relevant:

   - '`startTau'` - All within- and across-group Gaussian process timescales will
                  be initialized to `'startTau'`, given in the same units of time
                  as `'binWidth'`. The default is `2*binWidth`.

   - `'startEps'` - All within- and across-group Gaussian process noise variances
                  will be initialized to `'startEps'`. The default is `1e-3`.

   - `'startDelay' `- `'startDelay'` is an array with length corresponding to the
                  number of groups (areas) in the data. All delays to a
                  group (given in the same units of time as `'binWidth'`), will be
                  initialized to the corresponding entry of `'startDelay'`. By
                  default, all delays are initialized at `0`.

## Knobs that constrain the outputs of the fitting procedure

### 1) Learn or fix delays (`'learnDelays'`)
   DLAG automatically learns delays from data. However, if desired, delays
   can be fixed at their initial values throughout the fitting procedure.
   For example, fixing delays at `0` can provide run time benefits during
   cross-validation, when many models will inevitably find spurious across-group
   signals. In these cases, it can take many EM iterations for delays to
   converge, with little benefit. By default, `'learnDelays'` is `true`.

### 2) Maximum delay (`‘maxDelayFrac’`)
   This allows the user to bound the largest values the estimated delays can
   take,as described in the Methods section of the reference above.
   `‘maxDelayFrac’` is set by default to `0.5`, which means the magnitude of the
   largest allowed delay is `0.5` times the length of the shortest trial. This
   option can be turned off by setting `'maxDelayFrac'` to `Inf`, in which case
   delays will be optimized in an unconstrained manner.

## Knobs that determine what/where data gets saved to disk or overwritten

### 1) Base directory where the directory `'mat_results'` will be created (`'baseDir'`)
   By default, results are saved in the user's current directory
   (`'./mat_results'`). The user can change this location by setting the optional
   `'baseDir'` argument. Then, results will be saved to `'baseDir/mat_results'`.

### 2) Save train and test data, inferred trajectories (`'saveData'`)
   By default, train and test data, along with trajectories inferred during
   fitting and performance evaluation, will not be saved to disk. By setting
   `'saveData'` to `true`, the user can dictate that these data are saved to disk.
   Doing so could be useful for reproducibility. But beware -- one can quickly
   run out of disk space, depending on the dataset.

### 3) Overwrite or skip existing results files (`'overwriteExisting'`)
   By default, existing results files (that conflict with models to be fitted)
   will be overwritten. To skip over existing results files, set
   `'overwriteExisting'` to `false`.