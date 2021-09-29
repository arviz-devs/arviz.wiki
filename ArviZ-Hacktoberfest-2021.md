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


## How to check the preview of docs
Check the preview of the changes you have made by following the given steps:
1. Go to the checks of your PR. The last one is `docs/readthedocs.org:arviz`.
2. If this check has completed running and is successfully build(green tick), click on the `Details` button in front of it. 
3. It will open the docs, go to the webpage you made changes, and check the changes you have made to that file. 


**Note:** It will have a warning box that says "This page was created from a pull request (#Your PR number)." It will tell you the PR number whose changes have been implemented. 

This way you will be able to check the changes and test the links that you have changed. 
I have attached the screenshot for your help.

<img width="1000" alt="Screenshot 2021-09-17 at 8 19 39 AM" src="https://user-images.githubusercontent.com/47316899/133718936-bfa49d14-0fd3-4d41-ab6d-7e6b7de4bcd9.png">
 
