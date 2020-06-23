The across- and within-group latent variables output by DLAG are, in general,
unordered and arbitrarily scaled. Therefore, additional inference steps are
required to understand the prominence and/or significance of individual latent
variables and their associated parameters. Post-selection inference procedures
included in this codepack address one of two broad questions:

### 1. How prominent are the latent variables?
    
`bootstrapProminence.m` evaluates the prominence of each latent variable, where "prominence" is defined as the relative decrease in performance that results from removing a latent variable from the full model. An estimate of the variability of the prominence metric is obtained using bootstrapped trials.
       
`groupBootstrapProminence.m` evaluates the prominence of each latent variable in the same way as `bootstrapProminence.m`. However, prominence is considered within each observation group individually (whereas `bootstrapProminence.m` considers all groups jointly). `groupBootstrapProminence.m` and `bootstrapProminence.m` provide complementary pieces of a broader story about the model.
       
`findSharedDimCutoff.m` provides an indirect view of prominence. Given a DLAG loading matrix, it determines the minimum number of dimensions (regardless of type, i.e., within- or across-group) required to explain a certain proportion of the shared variance, across all groups jointly or within each group individually. These values are potentially less than the number of columns of the loading matrix, `C`.
       
Cross-validated performance of an orthonormalized DLAG model can also provide insight into the minimum number of across-group or within-group dimensions needed. (See **Cross-validation** for details.)
    
### 2. How uncertain are the parameter estimates?
    
`bootstrapDelaySignificance.m` answers this question in a binary fashion. It evaluates how signficantly each set of delays deviates from 0. Note that, a delay that does not deviate signficantly from zero does not necessarily imply that the model suffers from overfitting. For finite data, latent variables with long timescales, for example, will admit lower precision (greater uncertainty) in delay estimates. That is, a relatively wide range of delays associated with long-timescale latents might explain the data well.
       
`bootstrapGPparams.m` answers this question in a finer-grained fashion. It constructs boostrapped confidence intervals around all GP timescales and delays. The given DLAG model is re-fit to bootstrapped samples, keeping all observation model parameters fixed, and allowing GP timescales and delays to change.

NOTE: Post-selection inference prodedures should be applied **after** the optimal 
      model is selected via cross-validation. All procedures discussed above
      should be applied to the optimal model.