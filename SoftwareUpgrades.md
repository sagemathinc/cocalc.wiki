This page contains notes about new software upgrades for the "default" environment.


## 2019-01-20

- (new) [SageMath](https://sagemath.org) version 8.6 (`sage-8.6`) + Jupyter Kernel available (not the default yet!)
- (new) [Cadabra2](https://cadabra.science/) _"a field-theory motivated approach to computer algebra"_ available via `cadabra2` or in an [X11 desktop](https://doc.cocalc.com/x11.html) as `cadabra2-gtk` ([screenshot](https://storage.googleapis.com/cocalc-extra/2019-01-19-cadabra2.png))
- (chg) As announced previously, **Julia version 1** is the **default** now. Symlink `~/bin/julia` to `julia-0.7` if you need to switch back.
- (new): Julia 1 packages: SymPy, Combinatorics, UnicodePlots, Bokeh and Nemo
- (py3):
  - new:
    - [surprise](http://surpriselib.com/) 1.0.6
    - [python-twitter](https://github.com/bear/python-twitter) 3.5
    - [mlrose 1.0](https://mlrose.readthedocs.io/): Machine Learning, Randomized Optimization and SEarch. [example](https://cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/py3-mlrose.ipynb?viewer=share)
  - updates:
    - [sphinx](http://www.sphinx-doc.org/en/master/) 1.8.3
    - [statsmodels](https://www.statsmodels.org/stable/index.html) 0.9.0 + [patsy](https://patsy.readthedocs.io/en/latest/) 0.5.1 fixing some problems with formulas
    - [pymc3](https://docs.pymc.io/) 3.6
    - distributed 1.25.2
    - [Cython](https://cython.org) 0.29.2
    - llvmlite 0.27.0 & [numba](http://numba.pydata.org/) 0.42.0
    - [xarray](http://xarray.pydata.org/en/stable/) 0.11.2
    - [quandl](https://www.quandl.com/tools/python) 3.4.5
    - [plotly](https://plot.ly/python/) 3.5.0
    - [apache-libcloud](https://libcloud.apache.org/) 2.4.0
    - [black](https://github.com/ambv/black) 18.9b0

## 2019-01-12

* (r): [Rstan](https://mc-stan.org/users/interfaces/rstan) 2.18.2 → [demo worksheet](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/rstan.ipynb?viewer=share), with some setup instructions specific to CoCalc
* (py2/py3): [PyStan](https://pystan.readthedocs.io/en/latest/index.html) 2.18.1 ([demo](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/smc-build/pystan.ipynb?viewer=share))
* Julia 1:
  * JuMP & Ipopt ([demo](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/julia-1-jump.ipynb?viewer=share))
  * We'll also switch the default version of Julia to be 1.0.x soon!
* Linux updates, notably bazel 0.21
* Fonts: ocr-a, ocr-b, [opendyslexic](https://gumroad.com/l/OpenDyslexic), mononoki, comic-neue, linex, roboto, vollkorn, tuffy. [Testing some fonts in LuaTeX](https://share.cocalc.com/share/8baad8828430618da0446ee80d6ebcacb83bba14/fonts-luatex/fonts-in-luatex.pdf?viewer=share) ([tex source](https://share.cocalc.com/share/8baad8828430618da0446ee80d6ebcacb83bba14/fonts-luatex/fonts-in-luatex.tex?viewer=share))

## 2019-01-06

* Julia 1.0.3: comes with packages PyPlot, Plots, DifferentialEquations, Compat, LinearAlgebra, GLM, etc. now!
* Sage development version 8.6.rc0

## 2018-12-30

- Sage Development 8.6 beta0
- Sage 8.5 (not the default yet)
- (py3/new)
  - [PyFlux](https://pyflux.readthedocs.io)
  - [algopy](https://pythonhosted.org/algopy/)
  - [numdifftool](https://github.com/pbrod/numdifftools)
  - [xgboost](https://xgboost.readthedocs.io) 0.8.1
  - [joblib](https://joblib.readthedocs.io)
  - [qiskit](https://qiskit.org/) ([demo](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/quiskit.ipynb?viewer=share))
## 2018-12-22

- (py3)
  - **new**: [nbval](https://github.com/computationalmodelling/nbval) for unit-testing Jupyter Notebooks
- (x11)
  - **new**: [sqlitebrowser](https://sqlitebrowser.org/)
  - **updated**: OpenModelica 1.14
- (software)
  - SageMath development version 8.5.rc1
  - we have `sqlite` (version 2) and `sqlite3` (version 3) command line interface on board
  - Updated [Rust](https://www.rust-lang.org/) to 1.30
  - broad Linux package update
- (node/upd): npm 6.50, TypeScript 3.2.2, [prettier](https://prettier.io/blog/2018/11/07/1.15.0.html) from 1.11 to 1.15.3, ...
- (julia): removing deprecated 0.6 Jupyter kernel


## 2018-12-16

- (Py3)
  - **new:**
    - [Google API](https://developers.google.com/api-client-library/python/start/get_started): see our [quickstart notes](https://doc.cocalc.com/examples/google-api.html)
    - utility libs: [locket](https://github.com/mwilliamson/locket.py) 0.2.0, [partd](https://github.com/dask/partd/) 0.3.9
  - **updated:** [numpy](http://www.numpy.org/) 1.15.4, [pipenv](https://pipenv.readthedocs.io/en/latest/) 2018.11.26, [MyPy](http://mypy-lang.org/) 0.650 ([release notes](http://mypy-lang.blogspot.com/2018/12/mypy-0650-released.html)), [keras](https://keras.io/) 2.2.4
- (x11)
  - new: [QGIS](https://qgis.org), `gnome-system-monitor`, [SAOImage DS9](http://ds9.si.edu/site/Home.html)
  - updated: PyCharm
- (software/new): [ROOT](https://root.cern.ch/) version 6.14/06, released 2018-11-05. To work with graphical interface: first, open up an X11 environment, then start ROOT by calling `start-root` in the terminal.
- (Sage/upd) Sage Development updated to 8.5.rc0

Note about future updates:

- We will remove Julia 0.6.x (0.7 and 1.0 remains for now)
- Make the `python2` jupyter kernel choice more explicit (System's global version vs. SageMath's)


## 2018-12-08

- (Julia/upd) Julia 1.0.2 (`julia-1`) and packages CSV, DataFrames, Gadfly, Statistics, LinearAlgebra and GLM in default `julia` 0.7
- (Software/new) [sqlline](https://github.com/julianhyde/sqlline), JDBC for PostgreSQL and MySQL -- [#3400](https://github.com/sagemathinc/cocalc/issues/3400)
- (Linux/upd) various updates, only minor version number changes
- (X11/new) `kgraphviewer` and additional launcher buttons
- (Py3/upd) graphviz 0.10.1, mxnet 1.3.1, tellurium 2.1.3, jinja2 2.9.6, pymc3 3.5, scikit-image 0.14.1
- (Py2&3/new) [hmmlearn 0.2.1](https://hmmlearn.readthedocs.io/en/latest/)
- (Library) new entry [Scikit Image Tutorial](https://github.com/scikit-image/skimage-tutorials) and updates of several entries


## 2018-12-03

- (Sage/upd) Sage Development updated to 8.5.beta6

## 2018-12-01

- (Py3/new+fix) dask 1.0, distributed 1.25, dask-glm 0.2, dask-ml 0.11 -- [CoCalc example](https://share.cocalc.com/share/20e4a191-73ea-4921-80e9-0a5d792fc511/dask.ipynb?viewer=share) -- [Wiki page](https://github.com/sagemathinc/cocalc/wiki/Dask)
- (Py3/new) [Scikit-Optimize](https://scikit-optimize.github.io/) -- [CoCalc example](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/skopt.ipynb?viewer=share)


## 2018-11-28

- (Sage/upd) Sage Development updated to 8.5.beta5
- (Linux/upd) noteworthy minor updates: vs code: 1.29.1, bazel: 0.19.2, idle: 3.6.7, python3: 3.6.7, postgresql: 11.1
- (Py3/new) [NOAA SDK](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/noaa-sdk.ipynb?viewer=share)
- (Py3/upd) yapf 0.25, tensorflow 1.12, tensorboard 1.12, tensorflow-probability 0.5, scikit-learn 0.20.1, numba 0.40.1, arctic 1.73 (also Py2)

## 2018-11-13

- (Sage/upd) Sage Development updated to 8.5.beta3
- (C/new) [MLV-2 library](http://www-igm.univ-mlv.fr/~boussica/mlv/api/French/html/index.html) and [test on CoCalc](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/mlv-2/?viewer=share/)
- (Gap/upd) [GAP 4.10.0](https://mail.gap-system.org/pipermail/forum/2018/005826.html)


## 2018-11-10

* (Linux/upd) [git-lfs](https://git-lfs.github.com/) 2.6.0
* (X11/new)
  * [krita](https://krita.org/en/)
  * [darktable](https://www.darktable.org/)
  * [blender](https://www.blender.org/)
  * [pcb-gtk](http://pcb.geda-project.org/)
  * [gschem](http://www.geda-project.org/)
* (PY/upd) [dask](https://docs.dask.org/en/latest/) 0.20.1, [distributed](http://distributed.dask.org/en/latest/) 1.24.1
* (Py+Sage/new) [Automatic Differentiation "ad"](https://pythonhosted.org/ad/) 1.3.2 → [Demo](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/ad.ipynb?viewer=share)
* (R/new) [`hablar`](https://cran.r-project.org/web/packages/hablar/index.html)


## 2018-11-03

- (py2/py3 updates): Bokeh 1.0, Sphinx 1.8.1, Plotly 3.3.0, tensorflow 1.11 (py3 only), Pip 18.1
- (Sage/upd) Sage Development version updated to `8.5.beta2`
- (py3/new)
  - [Tensorflow Probability](https://www.tensorflow.org/probability/) Lib, especially for
    [edward2](https://github.com/tensorflow/probability/tree/master/tensorflow_probability/python/edward2#edward2)
    (formerly [edward](http://edwardlib.org/))
  - [sklearn-porter](https://github.com/nok/sklearn-porter#sklearn-porter): Transpile trained scikit-learn estimators to C, Java, JavaScript and others.
- (x11) xdotool, xclip, xvfb update
- (linux/upd) broad Linux update, in particular rustc 1.28, cargo 0.29, bazel 0.19, ...
- (node.js/upd) noteworthy are typescript 3.1.4, coffeescript 2.3.2, prettier 1.14.3, reveal-md 2.3.0 and tldr 3.2.5
- (R/upd) updating some packages like dplyr, knitr, data.table, plotly, etc.
- (R/new) [export](https://cran.r-project.org/web/packages/export/index.html) package
- (R/new) installing "swirl" courses globally for R. Create an "X11 Desktop" file, run `R`, and then start it:
   ```
   > require(swirl)
   > swirl_options(swirl_data_dir = "/home/user/swirl")
   > swirl()
   ```

## 2018-10-27

- (upd) SageMath 8.4 as the new default Sage version.
  * Run `sage_select` in a terminal to change the default in a project.
  * known issue: `libhomfly` not available, because it doesn't compile
* (upd) SageMath development version 8.5.beta0
- (new) [Tellurium](http://tellurium.analogmachine.org/) in Python 2 and 3. [example worksheet](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/tellurium.ipynb?viewer=share)
- (new) X11 releated: [nteract.io](https://nteract.io/), [atom editor](https://atom.io/) (to e.g. be able to install [juno for julia](http://junolab.org/) in your project), [Avogadro](https://avogadro.cc/), etc.
- (py2/py3) [monty library](http://guide.materialsvirtuallab.org/monty/) and [pivottablejs](https://pypi.org/project/pivottablejs/)


## 2018-10-18

- (new) Sage 8.4 (default still 8.3). Use `sage_select` to switch it, test it, and maybe give us feedback.
- (new) PostgreSQL 11 (default still 10). It's in `/usr/lib/postgresql/11/bin/`. To use it, fix your path, e.g. via `path-remove "/usr/lib/postgresql/10/bin"; path-append "/usr/lib/postgresql/11/bin"` in your `~/.bashrc`.
- (upd) overall Linux software update. notable:
  * git (1:2.17.1-1ubuntu0.3)
  * texlive-binaries (2017.20170613.44572-8ubuntu0.1)
- (new) xpra/websockify
- (new) couple of [X11 related software](x11-help), like PSPP, Gimp, LibreOffice, ...
- (fix) relaxing policies for ImageMagick to be able to run `convert` on PDF files.

## 2018-10-06

- (upd/enh) Julia 1.0.1 and associated [Julia Jupyter kernel](https://share.cocalc.com/share/b9bacd7b-6cee-402c-88ed-9d74b07f29a1/julia-1.ipynb?viewer=share)
  * in a terminal, run `julia-1` to get the 1.0.1 release.
- (new) [Ada programming language](https://gcc.gnu.org/wiki/GNAT) ([Ada wikibook](https://en.wikibooks.org/wiki/Ada_Programming)), including syntax highlighting of `*.adb` files
- (upd) overall Linux software update, in particular OpenCV libraries and `python-opencv`
- (new/lib) `libopenblas-dev` for building C/Fortran code on top of it
- (new/bin) screen, [powerline](https://powerline.readthedocs.io/en/latest/usage/shell-prompts.html), [glances](https://nicolargo.github.io/glances/), [docsify](https://docsify.js.org/#/?id=docsify), gnat (GNU Ada compiler)
- (env) changing `TERM=xterm-256color` default environment variable
- (env) global config file for `htop`
- (new/py2,py3): `prettytable`
- (chg) switching videochat from https://appear.in to https://meet.jit.si
- (new/py3) [jupytext](https://github.com/mwouts/jupytext/), [notedown](https://github.com/aaren/notedown), [control](https://sourceforge.net/projects/python-control/), and [slycot](https://github.com/python-control/Slycot)
- (upd/py3) jupyter nbconvert (just 5.3.1 to 5.4.0, but there could be [noticeable changes](https://nbconvert.readthedocs.io/en/latest/changelog.html#id1))
- (bug/py) there are known issues with `mpl_toolkits/Basemap` -- please use Ubuntu's Python 3 environment.

## 2018-09-29

- (upd) broad Linux software packages update, including minor updates to bazel, chrome, curl and python3.6
- (upd/py3) "pip3" 18.0, seaborn 0.9.0, geopandas 0.4.0, and scikit-learn 0.20.0
- (upd/py2) "pip2" 18.0, seaborn 0.9.0, tensorflow 1.10.1
- (rem/ac5) removing broken `pandas-datareader` from anaconda5 (no update available yet, use Ubuntu's Python 3)
- (new/npm) [tldr pages](https://tldr.sh/)

## 2018-09-23

- (upd) broad round of updating Anaconda 5 packages
- (rem) Removal of PostgreSQL 9.6. We provide the 10.x series by default.
  - for the purpose of [upgrading](https://www.postgresql.org/docs/10/static/pgupgrade.html), the old install is kept in `/usr/lib/postgresql/9.6/` for a little while.
- (fix) pandas-datareader incompatibility resolved
- (upd/py3) dask/distributed, SymPy 1.3, Numba 0.38.1/llvmlite, and pandas-datareader 0.7.0
- (upd/py2) pandas 0.23.4 and pandas-datareader 0.7.0
- (upd) LEAN (https://leanprover.github.io/) mathlib to rev `d0f1b21a9df64f`, located in `/ext/lean/lean-3.4.1-linux/mathlib/`.
- (new/py2+py3) [pyLADvis](https://pyldavis.readthedocs.io/en/latest/readme.html)
- (new) C++ 17 Jupyter kernel via [xeus-cling](https://github.com/QuantStack/xeus-cling/)
- (upd) [SageMath](https://sagemath.org)  [release 8.4.beta6 2018-09-22](https://groups.google.com/d/topic/sage-release/lKuxjPFGWVw/discussion)


## 2018-09-15
- (new) R packages: [roperators](https://happylittlescripts.blogspot.com/2018/09/make-your-r-code-nicer-with-roperators.html) and a couple from [R Views 2018-07](https://rviews.rstudio.com/2018/08/27/july-2018-top-40-new-packages/)
- (upd) bazel 0.17.1
- (upd) nodejs 8.12 (+ npm package updates)
- (upd) relaxing browser compatibility check specifically for newest Firefox 60.2 ESR
- (upd) major changes in handling [RMarkdown](https://rmarkdown.rstudio.com/) files
- (new) support for automatically processing [PythonTeX](https://ctan.org/pkg/pythontex) code in LaTeX documents
- (new) additional Library entries for RMarkdown and LaTeX/PythonTeX examples
- (new) first iteration to support [LEAN](https://leanprover.github.io/)
- (upd) SageMath 8.4.beta5 (released on 2018-07-16)

## 2018-09-11

- (upd) [GAP 4.9.3](https://www.gap-system.org/)
- (new/py3) Python 3 [RTree Spatial indexing](http://toblerity.org/rtree/) used in [geopandas](http://geopandas.org/)

## 2018-09-08

- (fix) irregularities with man-pages introduces in previous update
- (compat) Firefox 62 was released, which works well again with CoCalc's websocket over Cloudflare
- (upd/py3) tensorflow 1.10.1
- (upd/node) npm 5.6.0 → 6.4.1, typescript 3.0.3, CoffeeScript 2.3.1 and a couple other global node packages
- (upd/linux) headless chrome 69, and a couple of linux system libs
- (upd/sage) SageMath development 8.4beta4 available
- (upd/anaconda) broad package upgrade of Anaconda5 environment
- (chg) Jupyter plots done via R in Sage output SVG by default


## 2018-09-01

* (new) stapler python tool, a successor of pdftk (which is discontinued) -- https://github.com/hellerbarde/stapler

* (new) julia 0.7 upgrade: either keep the existing 0.6 line, or select 0.7

  * (old) you can still select a 0.6 kernel or run julia-0.6
  * for 0.7, only a few global libraries installed, i.e. those where precompiling works without errors
  * upon opening a jupyter file, you have to explicitly select the version

*  (upd) isochrones library: upgraded, and primarily updated a lot of datasets into $ISOCHRONES for dartmouth, but also some for "mist" -- https://isochrones.readthedocs.io/en/latest/

* (fix) no man/doc pages were installed. this is fixed now.

* (new) giac wrapper script to expose sage's binary globally in $EXT/bin/giac. Therefore cocalc  provides giac again. https://www-fourier.ujf-grenoble.fr/~parisse/giac.html

* (enh) web client: tightening browser requirements to inform affected users about https://bugzilla.mozilla.org/show_bug.cgi?id=1453204 

* (exp) experimental support for LEAN -- https://leanprover.github.io/
