## Hacktoberfest

[Hacktoberfest](https://hacktoberfest.digitalocean.com/) is a month-long celebration of open-source. It encourages all to participate in open-source and win cool swags. ArviZ is welcoming all to contribute to ArviZ code and documentation.  

## Contributing to ArviZ
ArviZ has opened special issues for beginners and newcomers to encourage them to participate in open-source. Go to the [ArviZ issue tracker](https://github.com/arviz-devs/arviz/issues) and explore the issues to start working. 
Please refer to [ArviZ Contributing Guide](https://arviz-devs.github.io/arviz/contributing/index.html) for all the guidance on creating issues and opening PRs.

## Adding docs references 


## Adding "See also" Section
All the functions in [API Reference](https://arviz-devs.github.io/arviz/api/index.html) guide should be updated to the "See also" section. For each function, this section will consist of the related functions to it. An example of "See also" section can be found on[arviz.compare](https://arviz-devs.github.io/arviz/api/generated/arviz.compare.html) page.

## Adding backend_kwargs
For adding backend_kwargs in the specific function e.g., `plot_autocorr`, follow the following steps:
1. Go to [arviz/plots/backend](https://github.com/arviz-devs/arviz/tree/main/arviz/plots/backends) directory.
2. Go to `matplotlib` and `bokeh` directories one by one. 
3. Go to the `.py` file of your function, e.g, `autocorrplot.py`.
4. Search `backend_kwargs`, and check which function it is being passed to. 
5. Click on the function, it will redirect to function definition files. 
6. On these pages, check the functions to which `backend_kwargs` are being passed, e.g. in the case of `plot_autocorr`, it is being passed to `figure()` on [line 101](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh/__init__.py#L101).