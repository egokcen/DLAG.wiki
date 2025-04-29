# How can I make the code run faster?

Depending on the dataset size, DLAG fitting can take minutes to hours
on a standard CPU. In the absence of parallelization, cross-validation is the 
ultimate speed bottleneck. If further speed-up is desired, one can consider the
following options:

### 1) Adjust `'segLength'`, as described in **Fitting Options**.

### 2) Use a smaller state dimensionality, either across or within areas.

   Tradeoff: Might not be able to capture all the structure in data.

   How to do it: Set `'xDim_across'` or `'xDim_within'`, optional arguments to
   `fit_dlag.m`.

   Run time scales roughly with `xDim^3` (either within or across).

### 3) Use fewer EM iterations.

   Tradeoff: EM might not have converged yet.

   How to do it: Set `'maxIters'`, an optional argument to `fit_dlag.m`.

   Run time scales linearly with `'maxIters'`.

### 4) Use a larger tolerance for parameter convergence.

   Tradeoff: EM might not have converged yet.

   How to do it: Set `'tolLL'` or `'tolParam'`, optional arguments to `fit_dlag.m`.

   DLAG can determine EM convergence based on two criteria: (1) LL improves by
   less than a set tolerance after a certain number of iterations; and
   (2) Across-area delays and timescales change by less than a set tolerance
   after a certain number of iterations. Note that, by default, `em_dlag.m` uses only
   criterion (1), and not criterion (2).

### 5) Adjust how frequently data log-likelihood is evaluated.

   Tradeoff: The EM algorithm might go a few more iterations than it needed to,
   given `'tolLL'`. But this is a very minor concern.

   How to do it: By setting `'freqLL'`, one can specify that data log-likelihood
   is only computed every `'freqLL'` EM iterations. By default, `'freqLL'` is `10`.

### 6) For cross-validation, use the parallelization option.

   How to do it: Set `'parallelize'`, an optional argument to `fit_dlag.m`.
   The number of workers can be specified with the `'numWorkers'` option.
   Tailor this value to your machine's specifications. Don't use more workers
   than the number of physical cores in your machine.

   Each model and each cross-validation fold will be trained simultaneously
   in an independent thread. If more models need to be fitted than there are
   workers, then models will be trained in batches of `'numWorkers'`.

### 7) Fit DLAG models via an approximate frequency domain approach (new in v2)

   Tradeoff: Frequency domain fitting can be orders of magnitude faster than
   its vanilla time domain counterpart, especially as trial length grows.
   However, the magnitude of timescales and time delays will tend to be underestimated,
   and dimensionalities will tend to be overestimated. Thankfully, these estimation
   biases shrink as trial length grows—precisely as the runtime benefit grows.

   How to do it: Set `fit_dlag`'s `'method'` optional argument to `'dlag-freq'`.

   See `demo_dlag_freq.m` for details, including some demonstration of the
   estimation biases introduced by the frequency domain approximation.

## Note on the use of C/MEX code

   The function `invToeplitz()`, which inverts Toeplitz matrices such
   as the GP RBF kernels, attains major runtime speedups by exploiting
   special properties of Toeplitz matrices in a C environment better
   suited to such computations (for loops).

   The function `makePrecomp()`, which calculates posterior covariance
   matrices within `learnGPparams.m`, attains major runtime speedups by
   offloading parallelizable/pipelineable computations to a C environment
   better suited to such computations (for loops).

   These improvements require the C/MEX MATLAB interface, whereby C
   code can be compiled and used from within MATLAB.  We have compiled
   this code on a number of platforms in the hopes that this will be
   seamless to the user, but some compilation may be required on the
   part of the user if he/she is using an unusual architecture (such as
   Solaris).

   If the proper mex files are not available, this compilation should
   be automatically done by the startup.m file, so please see the notes
   there that call the "`mex`" command.

   To understand more, please read "`help invToeplitz`" in
   util/invToeplitz.
   Please also read "`help makePrecomp`" in util/precomp/makePrecomp.
   Other useful files to read include `invToeplitzFast.m`,
   `invToeplitzFastZohar.c`, and `makePautoSumFast.c`.

   If you have not used MEX previously, try
   "`help mex`" and some of the online tutorials such as:
   http://www.mathworks.com/support/tech-notes/1600/1605.html .

   Importantly, all of this code is written to default to a native MATLAB
   code implementation if the mex file can not be properly executed.
   Though the user may lose significant runtime performance, the code
   should still work the same and produce identical answers.