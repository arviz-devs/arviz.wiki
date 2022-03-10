# ArviZ

ArviZ, is a project dedicated to promote and build tools for exploratory analysis of Bayesian models. It currently has a Python and a Julia interface.
ArviZ aims to integrate seamlessly with established probabilistic programming languages like PyStan, PyMC (3 and 4), Turing, Soss, emcee, Pyro, and to be easily integrated with novel or bespoke Bayesian analyses.
Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ libraries is to make it easy to process and analyze the results from those Bayesian models.

## Timeline
The timeline of the GSoC internships is available at the [GSoC website](https://developers.google.com/open-source/gsoc/timeline)

# Projects
Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Gitter](https://gitter.im/arviz-devs/GSoC).
Keep in mind that these are only ideas and that some of them can't be completely solved in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project you _must_ reach out on [Gitter](https://gitter.im/arviz-devs/GSoC). We will not accept 175h applications from people with whom we haven't discussed their time
commitments before submitting the application.

* [ArviZ Dashboards](#arviz-dashboards-python) (Python)
* [InferenceData R compatibility](#inferencedata-r-compatibility-r) (R)
* [New plots](#new-plots-python) (Python)
* [Native Julia plotting backends](#native-julia-plotting-backends-julia) (Julia)
* [Add Gen converter to ArviZ.jl](#add-gen-converter-to-arvizjl-julia) (Julia)
* [Speed-up and parallelize ArviZ](#speed-up-parallelize-and-distribute-arviz-python) (Python)
* [Add refitting algorithms to ArviZ](#add-refitting-algorithms-to-arviz-python) (Python)
* [Explore design ideas for plotting refactoring](#explore-design-ideas-for-plotting-refactoring-python) (Python)

Each project also lists some specific requirements needed to be able to successfully complete the project, general requirements are listed below.

Note that these requirements can be learnt while writing the proposal and during the community bonding period.
You should feel confident to work in any project whose requirements are interesting to you and you would like to learn about them, they are not skills all of which you are expected to know before writing your proposal.
We aim for GSoC to provide a win-win scenario where you benefit from an inclusive and thriving environment in which to learn and the library benefits from your contributions.

All projects requires being comfortable using ArviZ and understanding the relations between its 3 main modules: plots, stats and data.
However, unless specified otherwise, no specific knowledge of inference libraries or about the internals of `from_xyz` converter functions is needed.

### Python
Students working on Python projects should be familiar with Python, numpy and scipy and have basic xarray/`InferenceData` knowledge.
They should also be able to write unit tests for the added functionality using pytest and be able to enforce development conventions and use black, pylint and pydocstyle for code style and linting.

### Julia
Students working on Julia projects should be familiar with Julia, PyCall to use Python objects from within Julia, DataFrames and StatsBase.
They should also be able to write unit tests for the added functionality using Test.

### Project priority
The highest priority projects are (in no particular order): "Add Gen converter to ArviZ.jl", "Explore design ideas for plotting refactoring" and "InferenceData R compatibility". What does this mean? Organizations send a ranked list of their applicants to Google who then selects the x first ranked students. We will
use proposal quality as the main evaluation criteria, taking project priority into account only as a tie breaker between proposals of
similar quality. We recommend you to apply for the projects that interest you as you'll probably write a much better proposal for that and have better chance of being accepted. 

## Expected benefits of working on ArviZ
Students who work on ArviZ can expect their skillset to grow in
* Bayesian Inference libraries
* Bayesian modeling workflow and model criticism
* Matplotlib and/or bokeh usage (depending on project)
* xarray usage (depending on project)
* Numba or Dask optimization (depending on project)

---
## ArviZ Dashboards (Python)

The main proposal is to build a dashboard with linked plots, so inspecting multiple dimensions is easier.
At first the focus should be the ability  to call templates which only consume data.
Some of the possible templates should be prior + prior predictive, sample diagnostics, posterior + posterior predictive, loo, regression.
The ability to dynamically add or subtract new plots, change plot types, and manually select and save information should also be considered.
This dashboard could be built on top of Panel.
Although other alternatives might be explored.

### Required skills
People working on this project will need to be familiar with Panel (or alternative dashboard framework) and with ArviZ plotting and stats module.

### Expected outcome
The expected outcome is a prototype of a new library (or module within the ArviZ library) with building blocks for users to generate 
dashboards and a couple of working example dashboards built using said prototype. We don't expect the prototype written during GSoC to support including all ArviZ stats and plots as dashboard elements, but we do expect a writeup/developer guide explaining the design
of the prototype to make sure other people can continue the work after GSoC and add the rest of ArviZ functions.

### Info
* Expected size: 350h
* Difficulty rating: hard
* Potential Mentors: Ari Hartikainen, Osvaldo Martin

## InferenceData R compatibility (R)

Work together with [posterior](https://github.com/stan-dev/posterior) developers to enable data sharing between ArviZ and posterior via netCDF and Zarr files. Both posterior and ArviZ libraries store and analyze MCMC results (as autocorrelated samples with associated diagnostics and statistics). We would like users to be able to store their results as netCDF or Zarr files (from R, Python or Julia)
so that they can be loaded at another time with posterior (R) or ArviZ (Python or Julia). ArviZ already supports reading and writing
in both its Python and Julia interfaces, we are only missing R compatibility. This would allow researchers to for example share
a netCDF or Zarr file along with a published paper for readers to reproduce their analysis without needing to sample again from the model which can be quite expensive.

### Expected output
The expected output are R functions organized in a package (either posterior or an ArviZ R interface) that allow reading/writing
netCDF and Zarr files following the [InferenceData specification](https://arviz-devs.github.io/arviz/schema/schema.html) as/from the [posterior package data formats](https://mc-stan.org/posterior/reference/index.html#draws-objects-and-formats).

### Required skills
People working on this project should be familiar with R, the posterior package and one of the netcdf/zarr R packages.
Basic Python knowledge will also come in handy.

### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Oriol Abril, Aki Vehtari

## New plots (Python)

Add new plotting capabilities to ArviZ such as:
* [half-eye](https://mjskay.github.io/ggdist/) plots
* calibration plots for classification (see. e.g. https://avehtari.github.io/modelselection/diabetes.html) (notice that our loo_pit works for binary data)
* Discrete posterior predictive checks plots (see [#1103](https://github.com/arviz-devs/arviz/issues/1103))

The proposal should define which 2-3 plots are the target of the GSoC project.

### Expected output
The expected output is adding 2-3 [new plotting functions to ArviZ](https://arviz-devs.github.io/arviz/api/plots.html) that generate the
plots targetted in the GSoC proposal. Plots should be implemented in both matplotlib and bokeh.

### Required skills
People working on this project should be between familiar and proficient in matplotlib and/or bokeh.
They are also expected to understand the theory and data processing of the chosen plots.

### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Oriol Abril, Osvaldo Martin

## Native Julia plotting backends (Julia)
Add native plotting functions in Julia to take advantage of its multiple backends and ability to express complex combinations of plots with little code when plotting `InferenceData` objects. This will enable Julia users to take advantage of both faster and more flexible and composable plotting functions.
Check out https://github.com/arviz-devs/ArviZPlots.jl for more details and to see the current experimentation state.

### Expected output
New functions to ArviZPlots.jl that use native Julia plotting capabilities to visualize InferenceData objects.

### Required skills
People working on this project should be familiar with Plots.jl and/or Makie.jl, with `InferenceData`, and with the targeted plots. It may involve reimplementing ArviZ algorithms such as KDE or PSIS in Julia.

### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Seth Axen, Ravin Kumar

## Add Gen converter to ArviZ.jl (Julia)
Add a converter function to ArviZ.jl to transform inference results obtained with Gen.jl to `InferenceData`. The goal of ArviZ is
to provide tools for exploratory analysis of Bayesian models in a backend agnostic way. To do that we convert the data from
probabilistic programming frameworks to InferenceData which can then be used seamlessly in all our plotting and stats functions.
[Gen.jl](https://www.gen.dev/) is a relatively new probabilistic programming language which isn't compatible with ArviZ.jl yet.

### Expected output
Adding a `from_gen` function to ArviZ.jl that converts inference results from Gen.jl to InferenceData.

### Required skills
People working on this project should be familiar with the inference library Gen and with the `InferenceData` schema.

### Info
* Expected size: 350h
* Difficulty rating: easy
* Potential mentors: Seth Axen, Ravin Kumar

## Speed-up, parallelize and distribute ArviZ (Python)
ArviZ uses Numba optionally to speed up expensive calculations, achieving noticeable speed-ups in some cases.
Many ArviZ use-cases also require an optimization of the memory usage and of the resource handling.
Dask combines dynamic task scheduling optimized for computation and “Big Data” collections and it is compatible with both xarray and Numba.
The usage of Dask would allow to seamlessly use ArviZ with large databases that do not fit into memory and to optimize the distribution of computational resources.
The aim of this project is to make ArviZ compatible with Dask (work already started, see [Dask for ArviZ page](https://arviz-devs.github.io/arviz/user_guide/Dask.html)) and to build on top of Numba benchmarks to automatically calculate speed-ups provided by Dask in some examples.
A possible extension would be to work on optimizing `make_ufunc` with Numba.

### Expected output
The main expected output is to extend more ArviZ functions to support Dask backed xarray objects as input. This task might 
require also improving Numba integration in some functions, and the proposal can also choose a subset of ArviZ functions
to extend to Dask support to focus on Numba+Dask integration.

Numba related improvements should also have a benchmark associated. 

### Required skills
People working on this project should be familiar with the computational library/ies aimed to use in enhancing ArviZ (i.e.
Numba or Dask).
Here it may be needed to know about the supported inference libraries and the internals of `from_xyz` converters, for example if using Dask to allow out of memory computation.
Some benchmarking knowledge using asv is a plus.


### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Oriol Abril, Ravin Kumar


## Add refitting algorithms to ArviZ (Python)
Some of the probabilistic programming libraries that integrate with ArviZ allow to easily refit the model on a subset of the data (useful for cross-validation for example).
The use of sampling wrappers to call the inference libraries from within ArviZ would allow to include algorithms which require refitting to ArviZ.
Some interesting examples are the approximate Leave Future Out cross-validation, Importance Weighted Moment Matching or Simulation Based Calibration.

### Expected output
The aim of this project is to extend the sampling wrappers and to implement algorithms requiring refitting of the model.
See [example usages of the current wrapper implementation](https://arviz-devs.github.io/arviz/user_guide/sampling_wrappers.html) and the corresponding [api docs](https://arviz-devs.github.io/arviz/api/wrappers.html)

### Required skills
People working on this project should be familiar with at least 2 different inference libraries (the more the better though) as well as with the internals of the conversion process.
Moreover, they should understand the target algorithms both to design the sampling wrappers api with the final goal in mind and to be able to implement them using said wrappers.

### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Oriol Abril, Ravin Kumar

## Explore design ideas for plotting refactoring (Python)
We are brainstorming ideas to refactor the plotting module that would allow better composability and extensibility of 
ArviZ plotting. We have some ideas in other wiki pages: 
* https://github.com/arviz-devs/arviz/wiki/ArviZ-1.0-ideas
* https://github.com/arviz-devs/arviz/wiki/Plot-hierarchy

### Expected output
The expected output is a prototype implementation of the ideas in the links above. We don't expect the prototype to replicate all
ArviZ plots, only a small subset of it to evaluate the implementation and its feasibility as potential refactor for ArviZ.

### Required skills
People working on this project should be familiar with plot facetting and composition with both matplotlib and bokeh. 

### Info
* Expected size: 350h
* Difficulty rating: hard
* Potential mentors: Oriol Abril, Ari Hartikainen, Osvaldo Martin