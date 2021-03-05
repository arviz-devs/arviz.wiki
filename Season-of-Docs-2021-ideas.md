# ArviZ (Note need to update to 2021)

ArviZ, is a Python package for exploratory analysis of Bayesian models. ArviZ aims to integrate seamlessly with established probabilistic programming languages like PyStan, PyMC (3 and 4), Edward, emcee, Pyro, and to be easily integrated with novel or bespoke Bayesian analyses. Where the aim of the probabilistic programming languages is to make it easy to build and solve Bayesian models, the aim of the ArviZ library is to make it easy to process and analyze the results from those Bayesian models.

### Getting started

New contributors should first read the ArviZ [documentation](https://arviz-devs.github.io/arviz/index.html), its [contributing guide](https://github.com/arviz-devs/arviz/blob/master/CONTRIBUTING.md) and be familiar with the basics of Git and GitHub.

Contact us on [Gitter](https://gitter.im/arviz-devs/community)

## Ideas

* [Documentation refactor](#documentation-refactor)
* [Conversion guides](#conversion-guides)
* [Educational resources](#educational-resources)
* [Book exercises](#book-exercises)

---

### Documentation refactor
The user base of ArviZ is continuously growing, and with it, its capabilities and integration with other libraries and even other languages has also grown. The documentation related to ArviZ has also grown to keep up with this growth: some task specific guides like Numba were added when adding new features to ArviZ , the InferenceData schema specification was added to clarify the internal structure of InferenceData objects, etc. In summary, the documentation has been growing mostly motivated by necessity without a clear plan. We want to refactor ArviZ documentation to integrate seamlessly an overview of the library, task specific guides like Quickstart, Cookbook, xarray, Numba and refitting API, and other section like reference and educational resources.

#### References
* [ArviZ docs](https://arviz-devs.github.io/arviz/)
* [ArviZ.jl docs](https://arviz-devs.github.io/ArviZ.jl/stable/)
* [ArviZ educational resources](https://github.com/arviz-devs/Exploratory-Analysis-of-Bayesian-Models)

### Conversion guides
As explained in the description above, ArviZ aims to integrate with (m)any probabilistic programming languages. Given that each probabilistic programming language uses different objects to store inference results, a key component of ArviZ are the [converter functions](https://arviz-devs.github.io/arviz/api.html#data). After a successful conversion, plotting, diagnosing or calculating stats of the stored inference results is independent of the probabilistic programming language used. Each converter function has its specificities (some clear examples being constant data extraction in PyMC3 or log likelihood extraction in Pyro) and therefore, having a conversion guide for each of the inference libraries would make ArviZ more accessible. Other possible benefits could be: an extended guide (maybe using `from_dict`) to show what groups are needed for different common tasks such as posterior exploration, posterior predictive checks or model comparison using predictive accuracy; and having an overview of what features are supported by the different converted functions. Moreover, creating a template of _conversion guide_ would also ease the addition and documentation of new converter functions from new libraries like [mcx](https://github.com/rlouf/mcx).

#### References
* InferenceData [Cookbook](https://arviz-devs.github.io/arviz/notebooks/InferenceDataCookbook.html) (Python)
* InferenceData [Quickstart](https://arviz-devs.github.io/ArviZ.jl/stable/quickstart.html) (Julia)
* InferenceData schema specification [examples](https://arviz-devs.github.io/arviz/schema/schema.html#examples)
* [`from_emcee` docs](https://arviz-devs.github.io/arviz/generated/arviz.from_emcee.html#arviz.from_emcee)

### Educational Resources
One goal of ArviZ is to ease processing and analyzing Bayesian inference results. These tasks can sometimes be left out or be partially eclipsed by the inference itself, but they are still of paramount importance to the modeling process. There are several scientific papers providing the theory behind the methods implemented in ArviZ, not all them are written in a very accessible language specially for newcomers. The ArviZ's Educational Resources could help practitioners to better understand these methods and work as an introduction to those people willing to read those scientific papers to gain deeper understanding of susch methods. Additionally, there are several scattered resources and papers on recommended workflows and visualization tools for Bayesian modeling that could be ported to ArviZ as high-profile use cases and examples. All this would have the double benefit of informing ArviZ users about tools, diagnostics or plots they do not know about and letting non ArviZ users know about its capabilities.

#### References
[Exploratory-Analysis-of-Bayesian-Models](https://github.com/arviz-devs/Exploratory-Analysis-of-Bayesian-Models)
* Gabry, J., Simpson, D., Vehtari, A., Betancourt, M., & Gelman, A. (2019). Visualization in Bayesian workflow. Journal of the Royal Statistical Society: Series A (Statistics in Society), 182(2), 389-402.
* https://mc-stan.org/users/documentation/case-studies/pystan_workflow.html
* [Towards A Principled Bayesian Workflow](https://betanalpha.github.io/assets/case_studies/principled_bayesian_workflow.html) by Michael Betancourt, also has a [Python version](https://github.com/betanalpha/jupyter_case_studies/blob/master/principled_bayesian_workflow/principled_bayesian_workflow.ipynb)

### Book exercises
Most books include exercises and examples about the contents, some authors make the code used in the examples and the solutions to the exercises available as an open source repository. It is common to use these repositories (and ports of them) to showcase the capabilities of a library. There are several cases where ArviZ would benefit from being used in some of these repositories and ports as ArviZ would reach a wider user base and it would also keep pushing ArviZ to improve. The idea is to contribute to external repositories who are interested in using ArviZ to: update them to use ArviZ and make these resources reachable from ArviZ documentation. 
There is also the possibility of making a new ArviZ port if possible.

#### References
* Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). Bayesian data analysis. CRC press. with code examples in [Python](https://github.com/avehtari/BDA_py_demos)
* PyMC3 resources: https://github.com/pymc-devs/resources
