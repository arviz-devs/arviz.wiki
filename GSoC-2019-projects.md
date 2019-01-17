# ArviZ

ArviZ, is a Python package for exploratory analysis of Bayesian models. ArviZ aims to integrates seamlessly with established probabilistic programming languages like PyStan, PyMC, Edward, emcee, Pyro and easily integrated with novel or bespoke Bayesian analyses. Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ library is to make it easy to process and analyze the results from the Bayesian models.

## Getting started

New contributors should first read the [ArviZ documentation](https://arviz-devs.github.io/arviz/) and be familiar with [matplotlib](https://matplotlib.org/). Before tackling a bigger project it is a good idea to start with some beginner issues which can be found [here](https://github.com/arviz-devs/arviz/labels/Beginner) and [here](https://github.com/arviz-devs/arviz/labels/Good%20first%20issue). 

# Projects

* [Improve-model-comparison-functionality](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#improve-model-comparison-functionality)
* [Numba](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#numba)
* [Artists](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#artists)
* [Increase support for circular and discrete variables](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#increase-support-for-circular-and-discrete-variables)
* [Julia & R integration with NetCDF format](https://github.com/arviz-devs/arviz/wiki/GSoC-2019-projects#julia--r-integration-with-netcdf-format)


## Improve model comparison functionality
It is often the case that we are confronted to more than one model that potentially explain the same data. One way to choose a single model is to use an Information Criteria (IC). While probably the most widespread IC is Akaike Information Criteria, this IC is not general enough to be useful for Bayesian models. Fortunately, there is an alternative; the Widely Applicable Information Criterion (WAIC). This is a fully Bayesian criterion for estimating out-of-sample expectation, using the computed log pointwise posterior predictive density and correcting for the effective number of parameters to adjust for over-fitting. WAIC is applicable even if the posterior distribution is far from any normal distribution. It can be applied essentially to any Bayesian Model, including hierarchical models, mixture models, neural networks, etc. Yet another useful alternative is to compute approximate leave-one-out cross-validation (LOO-CV). ArviZ has support for both WAIC and LOO, but is still lacking of plots and diagnostics to ease the use and interpretation of this too metrics. This project is about implementing those. 

### Possible mentors
* Osvaldo Martin
* Ari Hartikainen

## Numba
[Numba](http://numba.pydata.org/numba-doc/latest/index.html) is an open source Just-In-Time (JIT) compiler that translates a subset of Python and NumPy code into fast machine code. The most common way to use Numba is through its collection of decorators that can be applied to your functions to instruct Numba to compile them. ArviZ use Numba. ArviZ has numba as an optional dependency, we aim to identify computational bottlenecks and speed up code using numba, specially for stats and diagnostics, and also implement xarrays ufuncs. 

### Possible mentors
* Colin Carrol
* Osvaldo Martin

## Artists
* Use matplotlib artists to simplify the API and provide

### Possible mentors
* Colin Carrol


## Increase support for circular and discrete variables
Currently ArviZ's plots distinguish between discrete and continuous variables. Histograms are used for discrete distributions (variables of integer type) and kernel density estimations (KDE) for continuous distributions (variables of float type). Some functions for circular variables are supported, but this type of variable is not automatically inferred, instead the users must specify they are working with circular variables. Overall the support for continuous variables is very good, not very good for discrete variables and very poor for circular variables. For example there are no proper plots for circular variables like circular KDEs or histograms. Diagnostic and stats are properly computed for circular variables but functions like `az.summary()` does not properly display them. This project aim to make all this 3 categories of variable ArviZ's first-class citizens.  

### Possible mentors
* Osvaldo Martin

### Julia & R integration with NetCDF format


### Possible mentors
* Ari Hartikainen
* Colin Carrol