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