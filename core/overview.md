# Overview

![Foundations Infographic](../images/ProjectPythia_Foundations_Infographic_v4.jpg)

You've made it to the **Core Packages** section of the book!

As you might know by now that Python is a programming language. To make your job easier, developers of this programming language provide users like you with libraries (or packages). Core libraries will help you with fundamental numerical functions, and high-level libraries will help you efficiently analyze and visualize your data. Some of these libraries are used all across the Python community, while others are domain-specific. Read below to learn more about core and high-level libraries, and domain-specific libraries of the geoscience community. We suggest that new users start with the [Foundational Skills](../foundations/overview) section in order to get the most out of the tutorials below.

:::{tip icon=false} ⏱️ Time to learn (this page)
20 minutes
:::

:::{note icon=false} ⏱️ Time to learn (cumulative)
11 hours
:::

## Core libraries

Most geoscience data analysis involves working with numerical arrays.
The default library for dealing with numerical arrays in Python is [NumPy](http://www.numpy.org/).
It has some built in functions for calculating very simple statistics
(e.g., maximum, mean, standard deviation),
but for more complex analysis
(e.g., interpolation, integration, linear algebra)
the [SciPy](https://scipy.org) library is the default.
If you’re dealing with particularly large arrays,
[Dask](https://dask.org/) works with the existing Python ecosystem
(including NumPy) to scale your analysis
to multi-core machines and/or distributed clusters (i.e. parallel processing).

Another common feature of geo-data science is time series analysis.
The Python standard library comes with a [datetime](https://docs.python.org/3/library/datetime.html)
package for manipulating dates and times.
NumPy also includes a [datetime64](https://numpy.org/doc/stable/reference/arrays.datetime.html)
module for efficient vectorized datetime operations
and the [cftime](https://unidata.github.io/cftime/) library
is useful for dealing with non-standard calendars.

When it comes to data visualization,
the default library is [Matplotlib](https://matplotlib.org/).
As you can see at the [Matplotlib gallery](https://matplotlib.org/stable/gallery/index.html),
this library is great for any simple (e.g., bar charts, contour plots, line graphs),
static (e.g., .png, .eps, .pdf) plots.
The [Cartopy](https://scitools.org.uk/cartopy/docs/latest/) library
provides additional plotting functionality for common geographic map projections.

## High-level libraries

While pretty much all data analysis and visualization tasks
could be achieved with a combination of the core libraries,
their flexible, all-purpose nature means relatively common/simple tasks
can often require quite a bit of work (i.e. many lines of code).
To make things more efficient for data scientists,
the scientific Python community has therefore built a number of libraries on top of the core stack.
These high-levels libraries aren’t as flexible
– they can’t do _everything_ like the core stack can –
but they can do common tasks with far less effort.

The most popular high-level data science library is undoubtedly [Pandas](http://pandas.pydata.org/).
The key advance offered by Pandas is the concept of the DataFrame, a two-dimensional labeled array:

![Pandas DataFrame schematic](https://github.com/pandas-dev/pandas/blob/c8e8651a1b9d45eb45a3f6cf7fad4c0152cc84bb/doc/source/_static/schemas/01_table_dataframe.svg)

Rather than referring to the individual elements of a data array using a numeric index
(as is required with NumPy),
the actual row and column headings can be used.
That means information from the cardiac ward on 3 July 2005
could be obtained from a medical dataset by asking for `data['cardiac'].loc['2005-07-03']`,
rather than having to remember the numeric index corresponding to that ward and date.
This labeled array feature,
combined with a bunch of other features that streamline common statistical (e.g., computing averages) and plotting tasks
traditionally performed with SciPy, datetime and Matplotlib,
greatly simplifies the code development process (read: less lines of code).

One of the limitations of Pandas
is that it’s only able to handle one- or two-dimensional (i.e. tabular) data arrays.
The [Xarray](https://docs.xarray.dev/) library was therefore created
to extend the labelled array concept to N-dimensional arrays:

![Xarray Dataset schematic](https://github.com/pydata/xarray/blob/5f670a74392e3b625dba283c75c6dc2a43be808b/doc/_static/dataset-diagram.png)

Not all of the Pandas functionality is available
(which is a trade-off associated with being able to handle multi-dimensional arrays),
but the ability to refer to array elements by their actual latitude (e.g., 20 South),
longitude (e.g., 50 East), height (e.g., 500 hPa) and time (e.g., 2015-04-27), for example,
makes the Xarray data array far easier to deal with than the NumPy array.
Like Pandas, Xarray has many built-in functions to perform common tasks,
such as rolling averages, computing a max/min along a given dimension, and resampling data.
As an added bonus,
Xarray also has built in functionality for reading/writing specific geoscience file formats
(e.g., netCDF, GRIB)
and incorporates Dask under the hood to make dealing with large arrays easier.

You will occasionally find yourself needing to use a core library directly
(e.g. you might create a plot with Xarray and then call a specific Matplotlib
function to customise a label on that plot),
but to avoid re-inventing the wheel your first impulse should always be
to check whether a high-level library like Pandas or Xarray has the functionality you need.
Nothing would be more heartbreaking than spending hours writing your own function
using the netCDF4 library for extracting the metadata contained within a netCDF file,
for instance,
only to find that Xarray automatically keeps this information upon reading a netCDF file.
In this way, a solid working knowledge of the geoscience stack
can save you a lot of time and effort.

## Domain-specific libraries

So far we’ve considered libraries that do general,
broad-scale tasks like data input/output, common statistics, visualisation, etc.
Given their large user base,
these libraries are usually written and supported by large companies/institutions
(e.g., the [Met Office](wiki:Met_Office) supports Cartopy)
or the wider PyData community (e.g., NumPy, Pandas, Xarray).
Within each sub-discipline of the geosciences,
individuals and research groups take these general libraries
and apply them to their very specific data analysis tasks.
Increasingly, these individuals and groups
are formally packaging and releasing their code for use within their community.
For instance, Andrew Dawson (an atmospheric scientist at Oxford)
does a lot of empirical orthogonal function (EOF) analysis and manipulation of wind data,
so he has released his [eofs](https://ajdawson.github.io/eofs/)
and [windspharm](https://ajdawson.github.io/windspharm/) libraries
(which are able to handle data arrays from NumPy or Xarray).
Similarly, a group at the Atmospheric Radiation Measurement (ARM) Climate Research Facility
have released their Python ARM Radar Toolkit ([Py-ART](http://arm-doe.github.io/pyart/))
for analysing weather radar data.

A great place to start learning about use-cases for domain-specific libraries across the geosciences is the [Pythia Cookbook Gallery](https://cookbooks.projectpythia.org). Also check out the [Pythia Resource Gallery](https://projectpythia.org/resource-gallery) and try filtering by domain. The [Python for Atmosphere and Ocean Science (PyAOS) package index](https://pyaos.github.io/packages/)
attempts to keep track of the domain-specific libraries in these subfields.


## Local environment and package dependencies

Running the notebooks in this section on your own computer often requires supporting packages beyond the headline libraries introduced above&mdash;for example, `pythia-datasets` to fetch example files, `netcdf4` and `nc-time-axis` for reading and plotting CESM2 netCDF datasets, `matplotlib` for Pandas and Xarray `.plot()` methods, `scipy`, `ffmpeg` for HTML5 animations, and `graphviz` / `python-graphviz` for visualizing Dask task graphs.

- **Full book environment (recommended)**: Follow [Interacting with Jupyter Books locally](../preamble/how-to-use.md#interacting-with-jupyter-books-locally) to install the complete `pythia-book-dev` environment from [`environment.yml`](https://raw.githubusercontent.com/ProjectPythia/pythia-foundations/main/environment.yml).
- **Minimal environment for a single section or notebook**: Create a targeted {term}`conda` environment from {term}`conda-forge` with `python`, `jupyterlab`, and the packages listed for your notebook below (see [Installing and Managing Python with Conda](../foundations/conda.md#setting-up-a-local-environment-for-pythia-foundations)). For example, to run the Xarray section locally without Cartopy or Dask graph visualization:

```
conda create --name pythia-xarray python jupyterlab xarray numpy pandas matplotlib pythia-datasets netcdf4 nc-time-axis
conda activate pythia-xarray
```

The table below lists the exact packages used by each Core notebook (all notebooks also require `python` and `jupyterlab` to execute locally; in the Foundational Skills section, [Quickstart: Zero to Python](../foundations/quickstart.ipynb) requires `numpy` and `matplotlib`). In `environment.yml`, `pandas` and `cftime` are installed automatically as dependencies of `xarray` and `netcdf4`, respectively, but should be specified explicitly when creating a minimal environment for Pandas or Data Formats alone.

| Section | Notebook | Direct imports | Supporting runtime packages |
| --- | --- | --- | --- |
| [NumPy](numpy.md) | [NumPy Basics](numpy/numpy-basics.ipynb) | `numpy` | &mdash; |
| [NumPy](numpy.md) | [Intermediate NumPy](numpy/intermediate-numpy.ipynb) | `numpy`, `matplotlib` | &mdash; |
| [NumPy](numpy.md) | [NumPy Broadcasting](numpy/numpy-broadcasting.ipynb) | `numpy` | &mdash; |
| [Matplotlib](matplotlib.md) | [Matplotlib Basics](matplotlib/matplotlib-basics.ipynb) | `matplotlib`, `numpy` | &mdash; |
| [Matplotlib](matplotlib.md) | [Histograms, Pie Charts, and Animations](matplotlib/histograms-piecharts-animation.ipynb) | `matplotlib`, `numpy` | `ffmpeg` (HTML5 animation output) |
| [Matplotlib](matplotlib.md) | [Annotations, Colorbars, and Custom Layouts](matplotlib/annotations-colorbars-layouts.ipynb) | `matplotlib`, `numpy`, `scipy` | &mdash; |
| [Cartopy](cartopy.md) | [Cartopy](cartopy/cartopy.ipynb) | `cartopy`, `matplotlib`, `numpy` | `proj` (installed with `cartopy`) |
| [Datetime](datetime.md) | [Datetime](datetime/datetime.ipynb) | Python standard library (`datetime`, `time`, `zoneinfo`; Python 3.9+) | &mdash; |
| [Pandas](pandas.md) | [Introduction to Pandas](pandas/pandas.ipynb) | `pandas`, `pythia-datasets` | `matplotlib` (used by `.plot()` methods) |
| [Data Formats](data-formats.md) | [NetCDF and CF: The Basics](data-formats/netcdf-cf.ipynb) | `netcdf4`, `cftime`, `numpy`, `pyproj` | `proj` (installed with `pyproj`) |
| [Xarray](xarray.md) | [Introduction to Xarray](xarray/xarray-intro.ipynb) | `xarray`, `numpy`, `pandas`, `pythia-datasets` | `netcdf4`, `matplotlib` |
| [Xarray](xarray.md) | [Computations and Masks with Xarray](xarray/computation-masking.ipynb) | `xarray`, `numpy`, `matplotlib`, `pythia-datasets` | `netcdf4`, `nc-time-axis` |
| [Xarray](xarray.md) | [El Niño–Southern Oscillation (ENSO) with Xarray](xarray/enso-xarray.ipynb) | `xarray`, `matplotlib`, `cartopy`, `pythia-datasets` | `netcdf4`, `nc-time-axis`, `numpy` |
| [Xarray](xarray.md) | [Dask Arrays with Xarray](xarray/dask-arrays-xarray.ipynb) | `dask`, `xarray`, `numpy`, `pythia-datasets` | `netcdf4`, `graphviz`, `python-graphviz` |

## Tutorials

- [NumPy](numpy.md): Core package for array computing, the workhorse of the Scientific Python stack
- [Matplotlib](matplotlib.md): Basic plotting, including line, scatter, and contour plots
- [Cartopy](cartopy.md): Plotting on map projections
- [Datetime](datetime.md): Dealing with time and calendar data
- [Pandas](pandas.md): Working with labeled tabular data
- [Data formats](data-formats.md): Working with netCDF data, a common geoscience data format
- [Xarray](xarray.md): Working with gridded and labeled N-dimensional data
