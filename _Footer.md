### Knobs in the preprocessing of data:

1) Data format (continuous-valued or spiking data) ('datFormat')

   The user has the option of inputting continuous-valued data:

   result = fit_dlag(runIdx, dat, 'datFormat', 'seq');

   or spikes in 1ms time bins:

   result = fit_dlag(runIdx, dat, 'datFormat', 'spikes');

   Continuous-valued data can be data of any modality that the user has already
   preprocessed. Spiking data will be further preprocessed and converted to
   binned spike counts.

2) Segment length ('segLength')

   Like GPFA, the time required for fitting a DLAG model scales roughly with
   T^3, where T is the number of timesteps in the longest trial.
   When different trials have the same number of timesteps, expensive
   computations can be reused. This provides motivation for having a
   small number of unique trial lengths in the dataset, as well as
   having those unique trial lengths be small.

   To speed up DLAG model fitting (by roughly 1.5 orders of
   magnitude), we first segment the trials into many segments of the
   same length ('segLength'). The DLAG model parameters are fit
   using those segments.  We then take those fitted parameters and
   the original (non-segmented) trials to extract full-length neural
   trajectories. All of this is done automatically in the code pack,
   but one knob the user can adjust is 'segLength', which can be
   passed as an optional argument into fit_dlag:

   result = fit_dlag(runIdx, dat, 'segLength', 50);

   Note that the optional argument (in this case, 50) is the number of
   timesteps, not units of time (e.g., the number of ms). If the optional
   argument is not passed in, fit_dlag.m will use a default of 20
   timesteps, which we found to be a reasonable value for various
   datasets. Segmenting can be turned off by setting 'segLength' to Inf,
   in which case the original (non-segmented) trials will be used for model
   fitting.

   The choice of 'segLength' should be guided by the following two
   considerations:

   a) Capturing longer timescales and/or delays

   In general, choosing a shorter 'segLength' gives faster DLAG model
   fitting.  However, 'segLength' should not be made so small that
   DLAG cannot find the longer timescales and/or delays, whose adverse
   effect can be quantified by evaluating cross-validated performance.
   Thus, one should typically choose as large of a 'segLength' as
   possible, as long as the run time is acceptable.  From our
   experience, the performance penalty due to segmenting is small and
   the run time gains are huge.

   b) Minimizing overlap

   The segmentation is performed with overlap, where the overlap is
   randomly distributed within a trial. There is always one segment
   that starts at the first timestep and another segment that ends at
   the last timestep.  Take, for example, a trial with 55 timesteps
   and 'segLength'=50.  There will be two segments, each 50 timesteps
   long, but 45 timesteps of overlap.  The overlap creates extra work
   for the fitting algorithm (i.e., it slows down the algorithm) and
   over-represents the central portion of trials (which may mean
   higher cross-validated prediction error). Thus, one should
   typically choose a 'segLength' that minimizes the amount of
   overlap in view of the distribution of original trial lengths.

3) Sample period or spike bin width ('binWidth')

   result = fit_dlag(runIdx, dat, 'binWidth', 20);

   For continuous-valued data, the 'binWidth' argument specifies the sample
   period at which the input data samples were acquired, or the bin width used
   to count spikes. 'binWidth' can be in any unit of time, but be consistent for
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
     makes the code run faster. Furthermore, a smaller 'segLength'
     (measured in number of timesteps) can be used to cover the same
     amount of absolute time. Running time scales roughly with
     segLength^3, subject to issues of overlap discussed above.

     The drawback of a larger bin width is less temporal resolution.  We
     recommend using the largest bin width possible that still gives
     reasonable temporal resolution. We typically use 'binWidth'
     values of 20, 50, or 100 msec. The default 'binWidth' is 20ms.