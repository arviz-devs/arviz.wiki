# ArviZ

ArviZ, is a Python package for exploratory analysis of Bayesian models. ArviZ aims to integrate seamlessly with established probabilistic programming languages like PyStan, PyMC (3 and 4), Edward, emcee, Pyro, and to be easily integrated with novel or bespoke Bayesian analyses. Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ library is to make it easy to process and analyze the results from those Bayesian models.

## Getting started

New contributors should first read the [ArviZ documentation](https://arviz-devs.github.io/arviz/), its [contributing guide](https://github.com/arviz-devs/arviz/blob/master/CONTRIBUTING.md) and be familiar with [matplotlib](https://matplotlib.org/) and familiar with the basics of git and [github](https://guides.github.com/activities/hello-world/).

Before tackling a bigger project it is a good idea to start with some beginner issues which can be found [here](https://github.com/arviz-devs/arviz/labels/Beginner) and [here](https://github.com/arviz-devs/arviz/labels/Good%20first%20issue). 

# Projects

* [Increase support for circular and discrete variables](#increase-support-for-circular-and-discrete-variables)

## Expected benefits of working on ArviZ
Students can who work on ArviZ can expect to their skillset to grow in
* Bayesian Inference libraries
* Bayesian modeling workflow and model criticism
* Matplotlib usage
* Numba optimization (depending on library)

## Increase support for circular and discrete variables
Currently ArviZ's plots distinguish between discrete and continuous variables. Histograms are used for discrete distributions (variables of integer type) and kernel density estimations (KDE) for continuous distributions (variables of float type). Some functions for circular variables are supported, but this type of variable is not automatically inferred, instead the users must specify they are working with circular variables. Overall the support for continuous variables is very good, not very good for discrete variables and very poor for circular variables. For example there are no proper plots for circular variables like circular KDEs or histograms. Diagnostic and stats are properly computed for circular variables but functions like `az.summary()` does not properly display them. This project aims to make all 3 categories of variables first-class citizens in ArviZ.  

### Possible mentors
* Osvaldo Martin
* Ravin Kumar
* Ari Hartikainen