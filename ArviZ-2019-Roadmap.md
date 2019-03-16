# Features
What stuff do we want in ArviZ?
* Artists
* Linear Counter Factual plots?
* VI support?

## GSOC Projects
Google Summer of Code proposals include details on desired functionality as well
https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects

# Testing
## Split testing into two primary chunks
Currently ArviZ test suite tests plotting and conversion numerous times, and requires all inference libraries to be present to test plotting and statistics code easily. Benefits of InferenceData abstraction would include
* Simpler testing of inference library independent functionality
* Elimination of repeated testing on same plotting code

General architecture is as proposed below
![io_arviz](https://user-images.githubusercontent.com/7213793/51845423-608c7000-22cc-11e9-8137-8413d96596ee.png)

![arviz_stuff](https://user-images.githubusercontent.com/7213793/51845500-7dc13e80-22cc-11e9-9649-011d20e25d62.png)

## Testing without needing all Inference Libraries
Currently testing requires all inference libraries to be present. For ease of use, and to encourage development, it would be beneficial to allow portions of test code to be run when only one Inference library is present  

https://github.com/arviz-devs/arviz/issues/553

## Docker Cache
ArviZ CI rebuilds entire docker container for every test branch. Caching certain portions would reduce CI time, helping increase development speed and reduce infrastructure load.

https://github.com/arviz-devs/arviz/issues/562

## Educational resources

Creation of educational material related to exploratory analysis of Bayesian models with ArviZ. The material will cover topics like data visualization and exploratory analysis of Bayesian models, thus we hope this will help to increase the literacy of the community regarding the theory and good practices related to Bayesian data analysis.

https://github.com/arviz-devs/arviz/wiki/TOC-educational-resources