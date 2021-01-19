# ArviZ

ArviZ, is a Python package for exploratory analysis of Bayesian models. ArviZ aims to integrate seamlessly with established probabilistic programming languages like PyStan, PyMC (3 and 4), Edward, emcee, Pyro, and to be easily integrated with novel or bespoke Bayesian analyses. Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ library is to make it easy to process and analyze the results from those Bayesian models.

## Getting started

New contributors should first read the [ArviZ documentation](https://arviz-devs.github.io/arviz/), its [contributing guide](https://github.com/arviz-devs/arviz/blob/master/CONTRIBUTING.md) and be familiar with [matplotlib](https://matplotlib.org/) and familiar with the basics of git and [github](https://guides.github.com/activities/hello-world/).

Before tackling a bigger project it is a good idea to start with some beginner issues which can be found [here](https://github.com/arviz-devs/arviz/labels/Beginner). 

# Projects
Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Gitter](https://gitter.im/arviz-devs/GSoC). Keep in mind that these are only ideas and that probably none of them can be completely solved in a single GSoC project. When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 


* [ArviZ Dashboards](#ArviZ-Dashboards)
* [InferenceData R compatibility](#InferenceData-R-compatibility)
* [New plots](#New-plots)
* [Support multiple observations](#support-multiple-observations)
* [Increase support for time-series and regressions](#increase-support-for-time-series-and-regressions)
* [Extend `InferenceData` capabilities](#extend-InferenceData-capabilities)
* [Speed-up and parallelize ArviZ](#speed-up-parallelize-and-distribute-arviz)
* [Add refitting algorithms to ArviZ](#add-refitting-algorithms-to-ArviZ)

## Expected benefits of working on ArviZ
Students who work on ArviZ can expect their skillset to grow in
* Bayesian Inference libraries
* Bayesian modeling workflow and model criticism
* Matplotlib and/or bokeh usage
* xarray usage
* Numba or Dask optimization (depending on project)

---
## ArviZ Dashboards

The main proposal is to built dashboard with linked plots, so inspecting multiple dimensions is easier. At first the focus should be the ability  to call templates which only consume data. Some of the possible templates should be prior + prior predictive, sample diagnostics, posterior + posterior predictive, loo, regression. The ability to dynamically add or subtract new plots, change plot types, and manually select and save information should also be considered. This dashboard could be built on top of Panel. Although other alternatives might be explored. 

### Possible mentors
* Ari Hartikainen


## InferenceData R compatibility: 

Work together with [posterior](https://github.com/stan-dev/posterior) developers to enable data sharing between ArviZ and posterior via netCDF.

### Possible mentors
* 

## New plots: 

New plotting capabilities: add new plots such as dot plots, [half-eye](https://mjskay.github.io/ggdist/) plots, calibration plots for classification (see. e.g. https://avehtari.github.io/modelselection/diabetes.html) (notice that our loo_pit works for binary data). ecdf / ecdf-difference with correct envelopes (Aki will have more info soon)


### Possible mentors
* 


## Support multiple observations
ArviZ currently stores the pointwise log likelihood values in a single variable called `log_likelihood` because this quantity is needed for information criteria calculation and for some model checking algorithms. This approach supports multidimensional observations but does not support having multiple observations nor calculating their LOO/WAIC. There is one ongoing proposal ([#794](https://github.com/arviz-devs/arviz/pull/794)) for the storage issue, but there is still plenty of work to do. For instance, it is not clear how to handle WAIC/LOO calculation with multiple variables -- see [#987](https://github.com/arviz-devs/arviz/issues/987) and references therein. This project aims to gather relevant literature on the subject in order to implement and document the proper algorithm for each case. 

### Possible mentors
* Osvaldo Martin
* Ari Hartikainen

## Increase support for time-series and regressions
Time-series and regressions play a very important role in modeling, and ArviZ currently lacks plots tailored to the typical needs of these models. Some examples of useful plots can be found in [#313](https://github.com/arviz-devs/arviz/issues/313) and [#512](https://github.com/arviz-devs/arviz/issues/512). This project aims to implement several plots to handle time-series and regressions, and whenever possible to extend them to multidimensional regressions.

### Possible mentors
* Ari Hartikainen
* Ravin Kumar
* Alexandre Andorra

## Extend `InferenceData` capabilities
Currently, one can get a subset of `InferenceData` objects only with the `.sel()` method, or by using the `sel` argument, both of which rely on xarray's `DataSet.sel()`. This provides only limited label-based selection capabilities. There are many cases where positional indexing is needed, or where there are repeated labels used as index. It may also be interesting to extend other methods from `xarray.DataSet` to `InferenceData`, such as some renaming or reindexing capabilities. The aim of this project is to define a suitable API and implement several helper methods to work with `InferenceData`. 

### Possible mentors
* Ari Hartikainen
* Oriol Abril
* Osvaldo Martin

## Speed-up, parallelize and distribute ArviZ
ArviZ uses Numba optionally to speed up expensive calculations, achieving noticeable speed-ups in some cases. Many ArviZ use-cases also require an optimization of the memory usage and of the resource handling. Dask combines dynamic task scheduling optimized for computation and “Big Data” collections and it is compatible with both xarray and Numba. The usage of Dask would allow to seamlessly use ArviZ with large databases that do not fit into memory and to optimize the distribution of computational resources. The aim of this project is to make ArviZ compatible with Dask, so that it may be used as an optional dependency and to build on top of Numba benchmarks to automatically calculate speed-ups provided by Dask in some examples. A possible extension would be to work on optimizing `make_ufunc`.

### Possible mentors
* Oriol Abril
* Ravin Kumar


## Add refitting algorithms to ArviZ
Some of the probabilistic programming libraries that integrate with ArviZ allow to easily refit the model on a subset of the data (useful cross-validation for example) -- see [771](https://github.com/arviz-devs/arviz/pull/771) to check the work in progress. The use of sampling wrappers to call the inference libraries from within ArviZ would allow to include algorithms which require refitting to ArviZ. Some interesting examples are the approximate Leave Future Out cross-validation or the Simulation Based Calibration. The aim of this project is to extend the sampling wrappers and to implement algorithms requiring refitting of the model.

### Possible mentors
* Oriol Abril


