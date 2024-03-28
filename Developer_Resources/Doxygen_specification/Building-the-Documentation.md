<!--TOC-->

# Table of Contents
* [Getting and Installing the Tools](#getting-and-installing-the-tools)
  * [doxygen](#doxygen)
    * [Syntax Highlighting](#syntax-highlighting)
  * [MathJax](#mathjax)
* [Building the Documentation](#building-the-documentation)
  * [Building Only a Single Package](#building-only-a-single-package)
  * [Looking at the Result](#looking-at-the-result)
  * [Html output postprocessing: `html_output_post_processing.py`](#html-output-postprocessing-html_output_post_processingpy)
    * [Getting it to work on Windows](#getting-it-to-work-on-windows)
  * [Testing the Documentation](#testing-the-documentation)
  * [Releasing the Documentation](#releasing-the-documentation)
  * [Changing things](#changing-things)
* [Building the Documentation in a Pull Request](#building-the-documentation-in-a-pull-request)

<!--TOC-->

## Getting and Installing the Tools


To build the CGAL documentation, we use two tools. In the following
documentation, we use `/path/to/branch` to refer to the path where you
have a checkout of your git branch on your disk.

### doxygen

`doxygen` generates documentation for individual CGAL packages.
We have added a few features and fixes to doxygen, which we
communicate to its author to get them included upstream. The official
documentation is built with this patched version while all the
patches are not integrated in the official release. You may try
it if you wish (see `https://github.com/CGAL/doxygen`),
but it is not required to build a correct version of your
documentation. A windows executable is available
[here](doxygen-1.8.4-patched.gz).

- doxygen 1.8.13 works almost well. [This branch](https://github.com/CGAL/doxygen/tree/release_1_8_13_patched)
  contains the patch for having less output when `EXTRACT_ALL=ON`.

- doxygen 1.8.11 (+1.8.12) generates an incomplete website: the treeview is missing.
Maybe our hackery is incompatible? Also too many things are exported in
tags. Only two consecutive runs doxygen can be done. After that the tag
files must be deleted to avoid many warnings.

- doxygen 1.8.10 generates an incomplete website: the treeview is missing.

- doxygen 1.8.8 gives a segmentation fault.

- doxygen 1.8.5 has a bug and cannot build correctly the target `BGL_doc`
after some tag files exists (it will fill the memory before crashing).


The only remaining extra patch corresponds to this bug report: [`502d15f`](https://bugzilla.gnome.org/show_bug.cgi?id=684978) Bug 684978 - `EXTRACT_ALL` creates superfluous detail sections. See also this [PR](https://github.com/doxygen/doxygen/pull/452).

There is also the current [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=770973)
about a blocking issue found in the 1.8.12 version.

#### Syntax Highlighting

-   Microsoft provides a
    [plugin](https://visualstudiogallery.msdn.microsoft.com/11a30c1c-593b-4399-a702-f23a56dd8548)
    for Visual Studio for syntax highlighting.
-   On Emacs there is [doxymacs](https://doxymacs.sourceforge.net/).

### MathJax

MathJax is required to be installed if you need to have typeset formulas
without an internet connection.

-   get MathJax:
    `git clone git://github.com/mathjax/MathJax.git /path/to/MathJax`
-   to configure the documentation to build with your local MathJax,
    change the CMake variable `CGAL_DOC_MATHJAX_LOCATION` to point to
    your locale MathJax

<b>Note:</b>

-   For alternative methods to get MathJax, see
    [here](https://docs.mathjax.org/en/v2.7-latest/installation.html).
-   You have the possibility to disable MathJax and use fixed size
    bitmap by setting `USE_MATHJAX = NO` in the config file
    `/path/to/branch/Documentation/BaseDoxyfile.in`.

## Building The Documentation

To build the documentation on Unix:

``` {.bash}
cd /path/to/cgal/build/dir
cmake -DBUILD_DOC:BOOL=ON /path/to/cgal/ # if not already done
make doc
```

Alternatively, if your branch is fresh enough and contains commit [`96c64d48`](https://github.com/CGAL/cgal/commit/96c64d4866546c7a843a41485eb25e877f931bd6)
(merge of PR [`#1444`](https://github.com/CGAL/cgal/pull/1444)), you can directly call cmake on the doc `CMakeLists.txt`,
which will skip the `CGAL` configuration steps

``` {.bash}
cd /path/to/cgal/build/dir
cmake /path/to/cgal/Documentation/doc # if you use a CGAL branch
# or
cmake /path/to/cgal/doc # if you use a CGAL release
make doc
```

If `make` does not find target "doc", it is probably because your
branch is too old. Try: `make Documentation_doc`.

To build the documentation with Visual Studio, build the `doc` target in
Visual Studio.

The CMake variable `CGAL_DOC_CREATE_LOGS` allows for more detailed logs in the
folder (`doc_log`) which shows warnings and errors that may not be shown when
building the documentation inside Visual Studio.

With a self-built doxygen, or with doxygen from MacPorts
(`/opt/local/bin/doxygen`) you will probably need to adjust the CMake
variable `DOXYGEN_EXECUTABLE` to point to the right location.

After that, a single run suffices.

This will generate the output for each package and a master package with
the Introduction, Preliminaries, and Installation manuals and a complete
index.

### Building Only a Single Package

Often you only want to work on one package and building the whole
documentation would take longer than you would like. To do this:

``` {.bash}
# in /path/to/cgal/build/dir
make My_package_doc
```

in Visual Studio build the target `My_package_doc`.

Doing this requires that the `doc` target has been built twice before.

In case you are working on a new package, make sure that you followed
the steps discussed
[here](Writing-Documentation#new-packages-and-doxygen-configuration).

### Looking at the Result

The result will be stored in `/path/to/cgal/build/dir/doc_output/`. The
main entry point is:
`/path/to/cgal/build/dir/doc_output/Manual/index.html`. The
documentation of a respective package can be found under
`/path/to/cgal/build/dir/doc_output/My_package/index.html`.

### Html output postprocessing: `html_output_post_processing.py`

The postprocessing of the html output is triggered by building the
target <b>`doc_with_postprocessing`</b>:

``` {.bash}
# in /path/to/cgal/build/dir
make doc_with_postprocessing
```

Internally, the script `html_output_post_processing.py` is used to do
some output cleaning in the html output of doxygen. This script:

-   turns specific classes into concepts.
-   performs some scrubbing of the documentation to remove duplicate
    files, small glitches and the like.
-   uses special icons in `Concept and class list` pages.
-   numbers the figures using CGAL doxygen macros.

This script requires at least Python 2 and the library
[PyQuery](https://pypi.org/project/pyquery/), and
[python-lxml](https://lxml.de/installation.html) v2.3.2 (or higher). To
check which python executable is used, you can check in your
`CMakeCache.txt` the value of `PYTHON_EXECUTABLE`.

Note that [pip](http://www.pip-installer.org/en/latest/) is a solution
to install python dependencies on machine you do not administrate.

#### Getting it to work on Windows

Using PIP
- Install python
- pip install libxml
- install bibtex via e.g. MiKTeX from https://miktex.org/
- install perl from https://strawberryperl.com/


Getting the postprocessing working on Windows, we have not checked with `pip`
yet, but we used `easy_install` instead.

-   *The recommended way to install setuptools on Windows is to download
    `ez_setup.py` and run it. The script will download the appropriate
    .egg file and install it for you.*
    [1](https://pypi.python.org/pypi/setuptools)
    [2](https://bootstrap.pypa.io/ez_setup.py)
-   Install the C++ libraries `libxml` and `libxslt`. As written on
    [3](http://www.xmlsoft.org/downloads.html) Igor Zlatkovic is now the
    maintainer of the Windows port, he provides binaries.
    [4](https://www.zlatkovic.com/libxml.en.html)
-   Add in `PATH` `C:\Python27`, `C:\Python27\Scripts`, and the `bin`
    directory of `libxml/libxslt`
-   In a `cmd.exe`
    -   run `easy_install lxml==2.3` to install the python bindings of
        libxml (the version is fixed to `2.3` as it is broken for the
        latest version)
    -   run `easy_install pyquery` to install the pyquery package

To check that everything is fine, you can run in a `cmd`

``` {.bash}
> python
>>> import lxml
>>> import pyquery
```

### Testing the Documentation

To create a small HTML overview detailing errors and warnings when
building the documentation use:

``` {.bash}
cd /path/to/cgal/build/dir
cmake -DBUILD_DOC:BOOL=ON -DCGAL_DOC_CREATE_LOGS:BOOL=TRUE /path/to/cgal/
make doc_and_publish_testsuite
```

### Releasing the Documentation

Use
`cmake -DBUILD_DOC:BOOL=ON  -DCGAL_DOC_RELEASE:BOOL=TRUE .. -DCGAL_DOC_MATHJAX_LOCATION:STRING=../../MathJax `
if you intend to make public the documentation.

-   The flag `CGAL_DOC_RELEASE` removes TODO-list, bug-list,...
-   The path related to MathJax indicates the relative location from a
    package directory (for example <https://doc.cgal.org/4.3/Kernel_23/>,
    or `doc_output/Manual` in your local build) to a local MathJax
    checkout on the server. This is required in particular when using
    `https`. Modern browsers protect users by disabling any `http` (like
    MathJax CDN) included in a `https` page.

### Changing things

The file `Documentation/Customizations.txt` contains a detailed list of
the customizations that are applied to doxygen. It should be maintained
if things are changed.

## Building The Documentation in a Pull Request

If you are a member of the CGAL project, you can use GitHub Actions to
generate documentation directly within a GitHub pull request.
See [this page](https://github.com/CGAL/cgal/wiki/Triggering-the-build-of-a-PR's-documentation)
for more information.

