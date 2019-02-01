# ArviZ

ArviZ, is a Python package for exploratory analysis of Bayesian models. ArviZ aims to integrate seamlessly with established probabilistic programming languages like PyStan, PyMC (3 and 4), Edward, emcee, Pyro, and to be easily integrated with novel or bespoke Bayesian analyses. Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ library is to make it easy to process and analyze the results from those Bayesian models.

## Getting started

New contributors should first read the [ArviZ documentation](https://arviz-devs.github.io/arviz/) and be familiar with [matplotlib](https://matplotlib.org/) and familiar with the basics of git and [github](https://guides.github.com/activities/hello-world/).

Before tackling a bigger project it is a good idea to start with some beginner issues which can be found [here](https://github.com/arviz-devs/arviz/labels/Beginner) and [here](https://github.com/arviz-devs/arviz/labels/Good%20first%20issue). 

# Projects

* [Improve model comparison functionality](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#improve-model-comparison-functionality)
* [Apply Numba project-wide](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#Apply-Numba-project-wide)
* [Increase support for circular and discrete variables](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#increase-support-for-circular-and-discrete-variables)

## Expected benefits of working on ArviZ
Students can who work on ArviZ can expect to their skillset to grow in
* Bayesian Inference libraries
* Bayesian modeling workflow and model criticism
* Matplotlib usage
* Numba optimization (depending on library)

## Improve model comparison functionality
It is often the case that we have more than one model that potentially explains the same data. One way to choose a single model is to use an Information Criteria (IC). While probably the most widespread IC is the Akaike Information Criteria, this IC is not general enough to be useful for Bayesian models. Fortunately, there is an alternative: the Widely Applicable Information Criterion (WAIC). This is a fully Bayesian criterion for estimating out-of-sample expectation, using the computed log pointwise posterior predictive density and correcting for the effective number of parameters to adjust for over-fitting. WAIC is applicable even if the posterior distribution is far from any normal distribution. It can be applied to essentially any Bayesian model, including hierarchical models, mixture models, neural networks, etc. Yet another useful alternative is to compute approximate leave-one-out cross-validation (LOO-CV). ArviZ has support for both WAIC and LOO, but is still lacking of plots and diagnostics to ease the use and interpretation of these two metrics. This project is about implementing those. 

### Possible mentors
* Osvaldo Martin
* Ari Hartikainen

## Apply Numba project-wide
[Numba](http://numba.pydata.org/numba-doc/latest/index.html) is an open source Just-In-Time (JIT) compiler that translates a subset of Python and NumPy code into fast machine code. The most common way to use Numba is through its collection of decorators that can be applied to your functions to instruct Numba to compile them. ArviZ uses Numba as an optional dependency, so that downstream projects may opt to use numba. We aim to identify computational bottlenecks and speed up code using numba, specifically for stats and diagnostics, and also implement xarrays ufuncs to broadcast across xarrays. 

### Possible mentors
* Osvaldo Martin
* Ravin Kumar
* Colin Carroll

## Increase support for circular and discrete variables
Currently ArviZ's plots distinguish between discrete and continuous variables. Histograms are used for discrete distributions (variables of integer type) and kernel density estimations (KDE) for continuous distributions (variables of float type). Some functions for circular variables are supported, but this type of variable is not automatically inferred, instead the users must specify they are working with circular variables. Overall the support for continuous variables is very good, not very good for discrete variables and very poor for circular variables. For example there are no proper plots for circular variables like circular KDEs or histograms. Diagnostic and stats are properly computed for circular variables but functions like `az.summary()` does not properly display them. This project aims to make all 3 categories of variables first-class citizens in ArviZ.  

### Possible mentors
* Osvaldo Martin
* Ravin Kumar
* Ari Hartikainen