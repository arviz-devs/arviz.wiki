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
For checking the preview of changes you have made in docs, take the following steps: 

1. Go to the checks of your PR. Wait for the last one `docs/readthedocs.org:arviz` to build successfully. The green tick indicates that the given check has been successfully built. 
2. When the check has been built, click on the `Details` button in front of it. 
  <img width="700" alt="Screenshot 2021-09-29 at 2 14 45 PM" src="https://user-images.githubusercontent.com/47316899/135239819-8a2385a5-263a-4de4-8aef-71bdf2a9782f.png">

3. It will take to you the preview of ArviZ docs of your PR.
4. Go to the webpage you are working on and check the preview of your changes on that page.  

**Note:** It will have a warning box that says "This page was created from a pull request (#Your PR number)." It will tell you the PR number whose changes have been implemented. 
   <img width="796" alt="Screenshot 2021-09-29 at 2 12 18 PM" src="https://user-images.githubusercontent.com/47316899/135239435-f991ed85-185c-49f8-a378-ec25936beb36.png">

This way you will be able to check the changes and test the links that you have changed. 



 
