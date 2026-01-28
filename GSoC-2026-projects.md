# ArviZ

ArviZ is a project dedicated to promoting and building tools for exploratory analysis of Bayesian models. It currently has a Python and a Julia interface. All projects listed below are for the Python interface.

ArviZ aims to seamlessly integrate with established probabilistic programming languages like CmdStanPy, PyMC, Turing, Soss, emcee, and NumPyro, and to be easily integrated with novel or bespoke Bayesian analyses.
Where the probabilistic programming languages aim to make it easy to build and solve Bayesian models, the ArviZ libraries aim to make it easy to process and analyze the results from those Bayesian models.

## Timeline
The timeline of the GSoC internships is available at the [GSoC website](https://developers.google.com/open-source/gsoc/timeline)

## General advise for GSoC applicants and participants
First and foremost, GSoC is NOT a code for hire program. Your results will matter, but they don't matter as much as your journey and learnings. You will be working on a completely new to you and complex codebase which means you will make mistakes. The mistakes themselves will never be an issue; what is a grave issue is repeating the same mistakes over and over because it shows you are not learning.

You can use LLMs if you so choose but we strongly discourage it. Again, the main goal of the program is learning which can be slowed or even completely hindered if relying on LLMs. Moreover, the context of the program is open source, where communication and trust are key. Asking your mentors and other maintainers to read an "LLM polished" PR description spanning 4 paragraphs instead of your initial 5 bullet points which contain the same information will only slow down the reviews you'll get. Moreover, we have seen it isn't strange in such cases for the PR description to not match the actual changes which pulverizes any trust you might have already gained.

# Projects
Below is a list of possible topics for your GSoC project. We are also open to other topics. Contact us on [Gitter](https://gitter.im/arviz-devs/GSoC) (we won't accept proposals on topics outside this idea list from people who haven't contacted us before).
Keep in mind that these are only ideas and that some of them can't be solved entirely in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project, you _must_ reach out to [Gitter](https://gitter.im/arviz-devs/GSoC). We will not accept 175h applications from people with whom we haven't discussed their time
commitments before applying.

* [Feature parity](#Feature-Parity)
* [DevOps improvement and standardization](#DevOps-improvement-and-standardization)


Students should be familiar with Python, NumPy, and SciPy.
They should also be able to write unit tests for the added functionality using PyTest and be able to enforce development conventions and use tox, pre-commit, pylint, ruff, mypy and other similar tools for code style and linting.

Each project also lists some specific requirements needed to be able to complete the project. Note that some of these requirements can be learned while writing the proposal and during the community bonding period. You should feel confident to work on any project whose requirements are interesting to you, and you would like to learn about them; they are not skills that you are expected to know before writing your proposal. We aim for GSoC to provide a win-win scenario where you benefit from an inclusive and thriving environment in which to learn and the library benefits from your contributions.


## Expected benefits of working on ArviZ
Students who work on ArviZ can expect their skills to grow in
* Bayesian Inference libraries
* Bayesian modelling workflow and model criticism
* Matplotlib, bokeh, plotly usage (depending on the project)
* Xarray usage (depending on the project)
* Modern DevOps tooling (depending on the project)

---

## Feature Parity

We have recently refactored ArviZ into three sub-packages: ArviZ-base, ArviZ-stats, and ArviZ-plots. You can see an example of this new structure in [arviz-plots](https://arviz-plots.readthedocs.io/en/latest). This refactor introduces changes to both the API and internal implementation, with most of the design decisions already established. However, the main task remaining is bringing existing features from legacy ArviZ into the new structure.

Some key features still missing include:

* 2D KDE plots
* Model comparison using PSIS-LOO-CV (both in arviz-stats and arviz-plots)
* Model criticism tools, such as prior and posterior predictive checks (mostly ArviZ-plots, including plot_ppc and specialized plots for discrete data)
* Sampling diagnostics, particularly visualization tools like rank plots, rank_ecdf plots, parallel coordinate plots, etc

To ensure full feature parity with legacy ArviZ, we need to reintroduce these functionalities while also incorporating some new features, such as additional LOO utilities.

Since these tasks are extensive, we do not expect a single student to implement all of them. Instead, students should discuss with the project developers to select the features that best match their interests, skills, and goals.
 
### Expected output

The expected output is a collection of implemented and tested features that enhance feature parity with the legacy version, accompanied by relevant documentation.

### Required skills

Participants focusing on plotting features should be familiar with plot faceting, and the grammar of graphics, and comfortable working with xarray. Basic knowledge of plotting libraries such as Matplotlib, Bokeh, and Plotly is also required.  

Those primarily interested in adding statistical or diagnostic features should have a good understanding of Bayesian statistics and be comfortable with xarray. Depending on the specific features they plan to implement, they should also be familiar with at least one of the following topics: prior/posterior predictive checks, model comparison, or sampling diagnostics.

### Info
* Expected size: 350h
* Difficulty rating: hard
* Potential mentors: Osvaldo Martin, Oriol Abril

## DevOps improvement and standardization
With the recent refactor we have started standardizing common development tasks using [tox](https://tox.wiki/en/stable/). We think this helps switch between the different ArviZverse repositories with minimal overhead, but the tasks in each repository have started to diverge. The packages are independent and have different needs, but we should also strive for a common baseline regarding docs, type hints, testing with stable versions and nightlies...

At the time of writing, ArviZ-base has a more complete and extensive infrastructure and DevOps tooling than the rest of the repositories but we'd like all of them to be more or less on par and also continue improving ArviZ-base's checks and automations. This will mean improving the tox settings, pre-commit and github actions workflows but also (and this will probably take even more time) add fixes and improvements on the libraries themselves, their docstrings and tests so all these new checks pass.

The main peculiarity of this project is it will have minimal Bayesian modeling knowledge involved which is a first ever for an ArviZ GSoC project.

### Expected output
The minimum expected output is all projects having:

* type hints through docstub
* tests treat warnings as errors
* tests with scientific python nightlies
* mypy (and/or similar) static typing checks

### Required skills


### Info
* Expected size: 350h
* Difficulty rating: medium
* Potential mentors: Oriol Abril