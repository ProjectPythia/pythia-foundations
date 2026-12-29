# NumPy

:::{image} https://github.com/numpy/numpy/raw/main/branding/logo/primary/numpylogo.svg
:alt: NumPy Logo
:width: 250
:::

This section contains tutorials on array computing with [NumPy](https://numpy.org) {cite:p}`harris2020array`.

---

From the [NumPy documentation](https://numpy.org/doc/stable/user/whatisnumpy.html):

> NumPy is the fundamental package for scientific computing in Python. It is a Python library that provides a multidimensional array object, various derived objects (such as masked arrays and matrices), and an assortment of routines for fast operations on arrays, including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation, and much more.

NumPy's position at the center of the scientific Python ecosystem means that all users should start here in their learning journey through the core scientific packages.

In [NumPy Basics](./numpy/numpy-basics), you will get an introduction to NumPy arrays, including how to create and perform basic operations on them, as well as the basics of indexing and slicing arrays.

[Intermediate NumPy](./numpy/intermediate-numpy) covers additional concepts related to indexing and slicing multidimensional arrays,
and [NumPy Broadcasting](./numpy/numpy-broadcasting) introduces the way NumPy treats arithmetic on arrays of different
shapes, which can help make your code more efficient by avoiding loops.

:::{note icon=false} ⏱️ Time to learn (cumulative)
1 hour 30 minutes
:::

:::{note icon=false} 📦 Packages used in this section
`numpy`, `matplotlib` (used in [Intermediate NumPy](./numpy/intermediate-numpy.ipynb)), plus `python` and `jupyterlab` for local execution. See [local setup instructions](../preamble/how-to-use.md#interacting-with-jupyter-books-locally) and the [full dependency table](overview.md#local-environment-and-package-dependencies).
:::
