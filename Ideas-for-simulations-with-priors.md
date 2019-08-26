# Summary from 14 Aug 2019

## Background

During our phone call we discussed two ways to improve upon our choice of vague priors:

1. Restrict/bound certain parameters based upon statistical scaling (eg, neither SD(proc err) or SD(obs err) can be more than SD(data)) or "insight" (eg, lower/upper bounds for diag(B));

2. Take priors from previous empirical or modeling studies (eg, estimated B-matrix for zooplankton in Ives et al. 2003).

## New simulations

We discussed focusing on only one food web configuration with a fixed length of time and (possibly) some number of NA's. From this, we considered fitting the model with flat/vague priors and then fitting again with more informative priors.

## New analysis

We discussed analyzing the L WA plankton community sensu Hampton et al. (2006), but with the inclusion of more informative priors from a paper like Ives et al. (2003).

## References

Auger-Méthé et al. (2016) [State-space models’ dirty little secrets: even simple linear Gaussian models can have estimation problems](https://doi.org/10.1038/srep26677)

See & Holmes (2013) [Reducing bias and improving precision in species extinction forecasts](https://doi.org/10.1890/14-2003.1)

***

# Ideas from 22 Aug 2019

Email from Eric:

> My first thought was that we could explore a few values of sigma for the half-normal prior (mean and variance are just a function of this single parameter) and then find the equivalent values of the 2 Student-t parameters (nu, sigma) or 2 Inverse Gamma parameters (a, b) that'd produce the same curve. It turns out that that line of thinking isn't very useful -- both the Student-t and IG priors are very flexible, and it's not too tricky to find values of the parameters for those that produce the same overall half-normal shape. So just changing sigma of the half normal isn't that interesting, because it'll keep everything normal. We could try to fix the mean or variance across parameterizations -- or something like the ratio of variance / mean?

MDS: Yeah, I played around with several different distributions and although overall sampling times were affected, there wasn't much difference among them.

> The second thought was to try to calculate the entropy/information in these various priors and try to make them somewhat similar -- though I think that's not typically done, and might bring up some red flags with reviewers. 

MDS: I think this would be pretty hard to pull off without the reviewers getting mired in the details. 

> Third, I think we could just pull a couple from the literature, or include a few that others have proposed -- examples from Gelman's book for example? The Student-t (3,0,2) prior is what the Stan people propose. Others would be the IG(0.001,0.001) one that's commonly used with JAGS, etc. 

MDS: I'm OK with this, which is basically what I'd done for the univariate version as well. My thought was that perhaps we could glean some prior values from the literature with respect to empirical estimates based upon multiple samples, etc.
