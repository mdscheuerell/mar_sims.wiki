# Methods Outline

What to compare? We need to think about what we want to use as a metric of comparison – for example, coverage / RMSE / etc. This can be done on the scale of individual parameters, grouped B elements (e.g. off-diag, diagonal) or all B elements combined. It’ll be easier for things like variance parameters 

## Sensitivities to time series length and/or Missing data
- EW: I think this is something we thought about before, and proposed 2-3 levels  
- MS: EW and I discussed using 3 lengths: 15, 25, 35  

## Replicate observations
- EW: Optional, because I’m thinking this is mostly important for TVVARSS, but would be good in general to help disentangle observation vs process errors  
- MS: I agree. I think we can save this for another exercise/paper

## Interaction strengths
- EW: We’ve narrowed down 3-4 topologies of the food webs. I wonder if it’s worth exploring the magnitudes of interactions within those too?  
- MS: I think we can stick with the topologies we've already developed, which were:
    - linear food chain (Carpenter et al (1985)  
    - 2 prey-types (Brooks & Dodson 1965)  
    - 2 basal prey (Paine 1966)

## Observation/measurement error	
- EW: This is something we’ve done, and would generally be pretty easy. I think we could use a MAR as one extreme, and compare this to SS models, with Mark’s Bayesian MARSS code  
- MS: EW & I talked about using 3 levels of obs error: 0%, 25%, 50%

## Process variance
- EW: Again, pretty easy. I think we’d previously looked at 2-3 levels of this. There’s a lot of published MAR models on plankton systems, and we could generate realistic values from those spp  
- MS: I think we could use some realistic values for our "species", but not worry about varying them within a particular trophic level or spp

## Missing covariates
- EW: I don’t think this is high priority, and maybe just left for the discussion. It would be a good lead into the time varying paper, because one way to deal with unknown / time-varying covariates would be to treat some of these parameters as time-varying  
MS: I agree. Let's leave this for another project

## Priors
- EW: Again, might be low priority. Some sensitivity to choice of priors – especially on the B matrix / interactions would be great though, because we’ve found with TVVARSS that B elements can be sensitive  
- MS: I think it's worth spending some time on this because the focus here is on the Bayesian aspect

## Model Mis-specification
- EW: I think we have this kind of built into the models. It could be as simple as adding/ removing a single off diagonal element, and fitting a couple alternative models (including an unconstrained B matrix)  
- MS: I agree that this is important. I don't think we need to do a comprehensive treatment as with the above topics, but it would be nice to show some examples of how/when things can go sideways.

