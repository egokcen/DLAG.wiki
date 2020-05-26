All DLAG functions assume continuous-valued data (e.g., binned spike counts).
In general, the DLAG codepack leaves much of the responsibility for appropriate
data preprocessing on the user. However, there is one helper function to convert
binary spiking data (in 1ms time bins) into binned spike counts:

```matlab
seq = getSeq(spikes, binWidth);
```

`getSeq` takes spiking data in `spikes` and converts it to spike counts (counted in
non-overlapping bins of width `binWidth`), stored in `seq`. The format of `seq` is 
compatible with all DLAG functions. See `getSeq` documentation for more details.

### Notes on the choice of `binWidth`:

   - A larger bin width means larger spike counts. Using a larger bin width
     is particularly important when firing rates are low across the neural 
     population.

   - A larger bin width also means fewer timesteps in each trial. This
     makes the code run faster. Furthermore, a smaller `'segLength'` option (measured in number of timesteps), 
     input to `fit_dlag.m`, can be used to cover the same
     amount of absolute time. Running time scales roughly with
     `segLength^3`, subject to issues of overlap (see discussion in **Fitting Options**).

   - The drawback of a larger bin width is less temporal resolution.  We
     recommend using the largest bin width possible that still gives
     reasonable temporal resolution. We typically use `'binWidth'`
     values of 20, 50, or 100 msec.
