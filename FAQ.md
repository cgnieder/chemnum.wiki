## My labels won't be replaced in the EPS

There are two common causes for this:

* **either the compilation process is wrong**

   make sure you have the `auto-pst-pdf` package includedand make sure you compile with `shell-escape` enabled; see for example [chemnum: compounds numbers don't replace TMP](https://tex.stackexchange.com/q/353614/)

* **or the EPS files can't be used**

  make sure your EPS file actually contains the tags which should be replaced; you can do this by opening the EPS file in a text editor and search for the corresponding string. See for example [Chemnum with Chemdraw 16.0.1.4 not working](https://tex.stackexchange.com/q/371450/), [Chemdraw 16 for Mac OSX not working with psfrag and label replacing/autonumbering](https://tex.stackexchange.com/q/315793/), or [No replacement of temporary labels by chemnum in a ChemDraw eps on Mac](https://tex.stackexchange.com/q/205057/)