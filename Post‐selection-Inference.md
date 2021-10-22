### How uncertain are the parameter estimates?
    
`bootstrapDelaySignificance.m` answers this question in a binary fashion. It evaluates how signficantly each set of delays deviates from 0. Note that, a delay that does not deviate signficantly from zero does not necessarily imply that the model suffers from overfitting. For finite data, latent variables with long timescales, for example, will admit lower precision (greater uncertainty) in delay estimates. That is, a relatively wide range of delays associated with long-timescale latents might explain the data well.
       
`bootstrapGPparams.m` answers this question in a finer-grained fashion. It constructs boostrapped confidence intervals around all GP timescales and delays. The given DLAG model is re-fit to bootstrapped samples, keeping all observation model parameters fixed, and allowing GP timescales and delays to change.

NOTE: Post-selection inference prodedures should be applied **after** the optimal 
      model is selected via cross-validation. All procedures discussed above
      should be applied to the optimal model.