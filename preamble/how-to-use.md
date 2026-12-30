# How to Use This Book


:::{tip icon=false} ⏱️ Time to learn
20 minutes
:::

## Overview

Pythia Foundations is a geoscience-flavored introduction to essential
tools in the {term}`scientific Python ecosystem` (SPE) and [Pangeo](https://pangeo.io)
stack. It covers the foundational knowledge that's needed to get started
with Python in the computational geosciences, as well as to become an
effective citizen-practitioner in key open geoscience software ecosystems.
The intended audience is anyone from undergraduate students through
established geoscientists who are relatively new to working in Python.
The tutorials in this book also serve as references and prerequisites
for the more advanced and domain-specific content in the [Pythia Cookbook Gallery](https://cookbooks.projectpythia.org).

## What's included

The {term}`scientific Python ecosystem` is a collection of
open source Python packages that support analysis, manipulation,
and visualization of scientific data. While Project Pythia is focused
on the geoscience communities, the material contained in Pythia
Foundations applies broadly, and may be useful to scientists, or
aspiring scientists, working in any number of disciplines. Pythia
Foundations makes very few assumptions about the experience level
of the reader other than having a background in math or science,
and being comfortable using a computer, including the command line
terminal (i.e., the [Unix shell](https://en.wikipedia.org/wiki/Unix_shell)).
Prior programming experience is not required.

Lastly, in addition to the Python language and a number of fundamental
scientific Python packages, Pythia Foundations covers two topics
that we believe are essential
to effectively using the SPE: {term}`GitHub`, for sharing workflows and
managing code; and {term}`Jupyter Notebook`s, the technology by which all
Pythia Foundations material is presented and which is quickly
becoming a standard format for scientific communication of computational
results.

## Organization of Pythia Foundations

Pythia Foundations is organized into two main sections as seen in
the sidebar on the left and the schematic below:
[Foundational Skills](../foundations/overview.md),
and [Core Scientific Python Packages](../core/overview.md).
The first, Foundational Skills, covers essential
material that all users of Project Pythia are expected to feel
comfortable with in order to make the most of the rest of the Project
Pythia content. The second, Core Scientific Python Packages, covers
what we believe are the most important and fundamental packages
in the Scientific Python Ecosystem. These packages serve as the
building blocks for many of the more geoscience focused components
of the Scientific Python Ecosystem.

![Foundations Infographic](../images/ProjectPythia_Foundations_Infographic_v4.jpg)

## _Time to learn_ guidance

Each individual chapter includes a time-to-learn estimate in a green callout box near the top of the page.
These typically range from 10 minutes up to one hour per page.

We also include cumulative learning times for each section on its overview page in a blue box. **For the entire book**, we estimate a total learning time of:

:::{note icon=false} ⏱️ Time to learn (cumulative)
22 hours
:::

These are meant to be helpful estimates for planning purposes but are not based on any rigorous data. Your mileage may vary.

## Running Pythia Foundations examples

All of the content in Pythia Foundations is authored in Markdown
and presented in the form of a [Jupyter
Book](https://jupyterbook.org) [@https://doi.org/10.25080/hwcj9957] with
“chapters” written as MyST Markdown documents or Jupyter Notebooks
[@https://doi.org/10.3233/978-1-61499-649-1-87]. The power
of Jupyter Notebooks is that they can contain both static text and
executable code that you can interact with. When you navigate to a
book chapter such as [Matplotlib
Basics](../core/matplotlib/matplotlib-basics)
you will see static text, Python code, and the rendered output of
that code in the form of the many figures that appear. In the case
of Matplotlib Basics these figures are produced by Matplotlib itself.
Viewing content in this manner is not much different than reading
a hardbound textbook. To get the full benefit of Jupyter Books you
can run, and even modify, the example code in real time! This
interaction allows you to experiment with different parameters and
observe instantly how results change.

There are two ways that you can execute the Pythia Foundations book
chapters. Both are described below.

![Annotated Pythia Foundations home page](../images/foundations_diagram.png)

### Interacting with Jupyter notebooks in the cloud via Binder

The simplest way to interact with a Jupyter Notebook is through
[Binder](https://binder.projectpythia.org), which enables the execution of a
Jupyter Notebook in the cloud. The details of how this works are not
important for now. All you need to know is how to launch a Pythia
Foundations book chapter via Binder. Simply navigate your mouse to
the top right corner of the book chapter you are viewing and click
on the rocket ship icon (see the screenshot above), and a text box will appear.
Type or paste the Pythia Binder link (`https://binder.projectpythia.org`) and click "Launch".
After a moment you should be presented with a
notebook that you can interact with. You’ll be able to execute code
and even change the example programs. At first the code cells
have no output, until you execute them by pressing
{kbd}`Shift`\+{kbd}`Enter`. Complete details on how to interact with
a live Jupyter notebook are described in [Running Notebooks in JupyterLab](../foundations/jupyterlab-notebooks.ipynb).

### Interacting with Jupyter Books locally

Sometimes it may make more sense to download a book chapter and run
it on your local laptop or PC. Perhaps you want to co-opt a notebook
for your own purposes, or load your own local data. Downloading an
individual chapter is trivial: click on the download icon, also
located in the top right corner of the book chapter you are viewing,
and click on the filename that appears.

That was the easy part. Getting the notebook to execute locally may
take a little more work. The book was created to run in a particular
Python environment, managed with conda. If you don't have a up-to-date
version of conda on your machine, you'll want to install one. A brief
introduction to installing conda is available [here](../foundations/conda.md).

Once you've installed conda you will need to create and activate a conda environment
that is compatible with Pythia Foundation's notebooks. This
can be done with two commands from the terminal, one to create the
environment and one to activate it:

```
conda env create --yes -f https://raw.githubusercontent.com/ProjectPythia/pythia-foundations/main/environment.yml
conda activate pythia-book-dev
```

:::{note}
The complete list of packages required to run all of Pythia Foundations is defined in [`environment.yml`](https://raw.githubusercontent.com/ProjectPythia/pythia-foundations/main/environment.yml) (installed from {term}`conda-forge`). It includes:

- **Core scientific Python packages**: `numpy`, `matplotlib`, `cartopy`, and `xarray` (with `pandas` installed alongside `xarray`)
- **Supporting data, plotting, and parallel-computing packages**: `pythia-datasets`, `netcdf4`, `nc-time-axis`, `cftime` (installed with `netcdf4`), `pyproj`, `proj`, `scipy`, `dask`, `ffmpeg`, `graphviz`, and `python-graphviz`
- **Notebook and book-authoring tools**: `python`, `jupyterlab`, `jupyterlab-myst`, `mystmd`, and `pre-commit`

If you only want to run an individual section or notebook locally, see [Local environment and package dependencies](../core/overview.md#local-environment-and-package-dependencies) for a per-notebook dependency breakdown and instructions for creating a smaller conda environment.
:::

You should only need to create the environment once (run the first
command above). But if you download another notebook later, you will
need to activate _pythia-book-dev_ if
it is not currently active, for example if you open up a new
terminal window, or deactivate _pythia-book-dev_ explicitly with
the `conda` command. Again, more information on conda can be
found [here](../foundations/conda.md).

Now that your _pythia-book-dev_ environment is activated,
change your working directory to the
location where you downloaded the notebook (.ipynb file) and start
the Jupyter Notebook server. For example if you downloaded the
notebook file to your home directory you would do:

```
cd ~
jupyter lab
```

A local Jupyter Notebook server should open in your web browser.
Simply open the .ipynb file using the Notebook server’s file browser
and you are good to go. If you want to work with many Pythia Foundations
notebooks, you might want to “clone the site”
and download all of the notebooks. First, click on the GitHub icon (see the screenshot above)
to open the Pythia Foundations GitHub repository.
Then follow the instructions in our Getting Started with GitHub
[guide](../foundations/getting-started-github.md)
for cloning a repository. The steps used above for configuring your
conda environment should work for this method as well.
