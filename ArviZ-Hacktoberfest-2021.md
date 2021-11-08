## Hacktoberfest

[Hacktoberfest](https://hacktoberfest.digitalocean.com/) is a month-long celebration of open-source. It encourages all to participate in open-source and win cool swags. ArviZ is welcoming all to contribute to ArviZ code and documentation.  

## Contributing to ArviZ
ArviZ has opened special issues for beginners and newcomers to encourage them to participate in open-source. Go to the [ArviZ issue tracker](https://github.com/arviz-devs/arviz/issues) and explore the issues to start working. 
Please refer to [ArviZ Contributing Guide](https://arviz-devs.github.io/arviz/contributing/index.html) for all the guidance on creating issues and opening PRs.

We also ask you to be patient with reviews. We all want to get the PRs merged as well as making sure that they count for hacktoberfest, 
however, especially for your first contributions, you should expect to have some review comments requesting further changes or
tweaks to your PR. Moreover, we are often not able to review due to job time constraints (most of us are volunteers) or personal
reasons. Even if we try our best, it is not strange that it can take a few days for us to review. 

## Adding docs references 
Add the links in the docstring of doc using the following guidelines:

* Add links to the ArviZ functions and classes using [Cross-referencing with Sphinx](https://docs.readthedocs.io/en/stable/guides/cross-referencing-with-sphinx.html).
* Add links to the xarray functions and classes using [Intersphinx](https://docs.readthedocs.io/en/stable/guides/intersphinx.html).
* Add the rest of the external links using this [syntax](https://sublime-and-sphinx-guide.readthedocs.io/en/latest/references.html#links-to-external-web-pages).

## Adding "See also" Section
All the functions in [API Reference](https://arviz-devs.github.io/arviz/api/index.html) guide should be updated to the "See also" section. For each function, this section will consist of the related functions to it. An example of "See also" section can be found on [arviz.compare](https://arviz-devs.github.io/arviz/api/generated/arviz.compare.html) page.

## Adding backend_kwargs
Most of the functions contain `backend_kwargs` as an argument. It is required to add the references of functions to which they are passed as arguments. To add the related functions in `backend_kwargs` of a specific function, do the following steps:

If you go to these directories, you will notice they consist of the `.py` file of all the functions. For example, if you are updating `plot_autocorr`, both these folders will contain `plot_autocorr.py`. We need to check the `.py` files in both directories. Let's start with `matplotlib`.

3. Go to your function file in [matplotlib directory](https://github.com/arviz-devs/arviz/tree/main/arviz/plots/backends/matplotlib).

4. First of all, search the keyword `backend_kwargs` in the `.py` file. Now, check the function to which it is being passed as an argument. If you hover over the function, it will turn yellow, and clicking on the function will take you to the function definition points.
For example, in the case of `plot_autocorr`, we will search `backend_kwrags` in [matplotlib/autocorrplot.py](https://github.com/arviz-devs/arviz/blob/main/arviz/plots/backends/matplotlib/autocorrplot.py). `backend_kwargs` are being passed to the `create_axis_grid()` function on [line 46](https://github.com/arviz-devs/arviz/blob/main/arviz/plots/backends/matplotlib/autocorrplot.py#L46), if we click on `create_axes_grid`, we can see the two places where it is defined, i.e., `bokeh/__init__.py` and `matplotlib/__init__.py`.
<img width="700" alt="Screenshot 2021-09-29 at 3 35 00 PM" src="https://user-images.githubusercontent.com/47316899/135252623-c5764308-3c00-4ff4-8e6a-1ccde4d66c0e.png">

5. Go to the files where the function is defined one by one, and search again `backend_kwargs`. For example, in case of `plot_autocorr`, we will go to [matplotlib/__init__.py](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/matplotlib/__init__.py#L31) and [bokeh/__init__.py](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh/__init__.py#L34). If we search `backend_kwargs` in these files, we will see that it is being passed to `subplots()` and `figure()` in [matplotlib/__init__.py on line 55](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/matplotlib/__init__.py#L55) and [bokeh/__init__.py on line 111](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh/__init__.py#L111), respectively.

6. Repeat steps # 4 and 5 for [backends/bokeh](https://github.com/arviz-devs/arviz/tree/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh).

7. Now, we got the related functions. The next step is to add references to these functions.
   Use the following syntax to add the function.
   ```
   :func:`function_name`
   ```
   For example, the code for adding {meth}`xarray.Dataset.sel`, {func}`matplotlib.pyplot.subplots` and
   {func}`bokeh.plotting.figure` is given below.
   ```
   :meth:`xarray.Dataset.sel`, :func:`matplotlib.pyplot.subplots` and :func:`bokeh.plotting.figure`
   ```

   You can also go to [matplotlib documentation](https://matplotlib.org/stable/contents.html) and [bokeh documentation](https://docs.bokeh.org/en/latest/index.html) to search these functions.


1. Go to [arviz/plots/backends](https://github.com/arviz-devs/arviz/tree/main/arviz/plots/backends) directory. It consists of two folders, i.e.,`matplotlib` and `bokeh`.
2. Both of these directories consist of the `.py` file of your function. For example, if you are updating `plot_autocorr`, both these folders will contain `plot_autocorr.py`. We need to check the `.py` files in both directories. Let's start with `matplotlib`.
3. Go to your function file in [matplotlib directory](https://github.com/arviz-devs/arviz/tree/main/arviz/plots/backends/matplotlib). 
4. Search the keyword `backend_kwargs` in the `.py` file and check which functions it is being passed to. If you hover over that function, it will turn yellow. Clicking on the function will show you the function definition points. For example, in the case of `plot_autocorr`, we will search `backend_kwrags` in [matplotlib/autocorrplot.py](https://github.com/arviz-devs/arviz/blob/main/arviz/plots/backends/matplotlib/autocorrplot.py). `backend_kwargs` are being passed to the `create_axis_grid()` function, if we click on it, we can see the two places where it is defined. 
<img width="700" alt="Screenshot 2021-09-29 at 3 35 00 PM" src="https://user-images.githubusercontent.com/47316899/135252623-c5764308-3c00-4ff4-8e6a-1ccde4d66c0e.png">

5. Go to the files where the function is defined, and search again `backend_kwargs`. For example, in the case of `plot_autocorr`, we will go to [matplotlib/__init__.py](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/matplotlib/__init__.py#L31) and [bokeh/__init__.py](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh/__init__.py#L34). If we search `backend_kwargs` here, we will see that it is being passed to `subplots()` and `figure()` in [matplotlib/__init__.py on line 55](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/matplotlib/__init__.py#L55) and [bokeh/__init__.py on line 111](https://github.com/arviz-devs/arviz/blob/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh/__init__.py#L111), respectively. 
6. Repeat steps # 4 and 5 for [backends/bokeh](https://github.com/arviz-devs/arviz/tree/a934308e8d8f63b2b6b06b3badf7c93a88112c97/arviz/plots/backends/bokeh).
7. We need to add references to the functions we got in step # 5. 
8. You can go to [matplotlib documentation](https://matplotlib.org/stable/contents.html) and [bokeh documentation](https://docs.bokeh.org/en/latest/index.html) to search the functions. 
9. Use the following syntax to add the function.
```
:func:`function_name`
```
For example in case of `figure()` we will use: 
```
:func:`bokeh.plotting.figure`
```

## How to check the preview of docs
For checking the preview of changes you have made in docs, take the following steps: 

1. Go to the checks of your PR. Wait for the last one `docs/readthedocs.org:arviz` to build successfully. The green tick indicates that the given check has been successfully built. 
2. When the check has been built, click on the `Details` button in front of it. 
  <img width="700" alt="Screenshot 2021-09-29 at 2 14 45 PM" src="https://user-images.githubusercontent.com/47316899/135239819-8a2385a5-263a-4de4-8aef-71bdf2a9782f.png">

3. It will take to you the preview of ArviZ docs of your PR.
4. Go to the webpage you are working on and check the preview of your changes on that page.  

**Note:** It will have a warning box that says "This page was created from a pull request (#Your PR number)." It will tell you the PR number whose changes have been implemented. 
   <img width="796" alt="Screenshot 2021-09-29 at 2 12 18 PM" src="https://user-images.githubusercontent.com/47316899/135239435-f991ed85-185c-49f8-a378-ec25936beb36.png">

This way you can test your changes without even building the docs.