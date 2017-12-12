## Purpose

This page contains a list of issues commonly encountered when installing/using QISKit and the supporting software, along with suggested solutions where available.

## Topics

* [General notes](#general-notes)
* [Errors during `pip install qiskit`](#errors-during-pip-install-qiskit)
    * [Cannot remove entries from nonexistent file easy-install.pth](#cannot-remove-entries-from-nonexistent-file-easy-installpth)
* [Problems running "Getting Started with the QISKit SDK" Jupyter notebook](#problems-running-getting-started-with-the-qiskit-sdk-jupyter-notebook)
* [Problems running Jupyter notebook cells containing "import" statements](#problems-running-jupyter-notebook-cells-containing-import-statements)
* [Problems running "Superposition and entanglement" Jupyter notebook](#problems-running-superposition-and-entanglement-jupyter-notebook)

### General notes
* Except when specified, commands listed below should be run from an OS command prompt, not a Jupyter notebook.

### Errors during `pip install qiskit`

#### Cannot remove entries from nonexistent file easy-install.pth

If this occurs, in a new conda environment, and before doing `pip install qiskit`, upgrade setuptools:

```
pip install --upgrade setuptools --ignore-installed
pip install qiskit
```

### Problems running "Getting Started with the QISKit SDK" Jupyter notebook
* **Error at `make env`: command not found** On Mac or Windows, the most likely issue is that you don't have a make utility installed. If running Mac OS X, you can get a make utility by downloading Xcode from the App Store. If running Windows, you would likely need to install multiple additional utilities; the easiest solution is probably to simply run the following commands instead of trying to use the makefile: `conda create -y -n QISKitenv python=3 pip; activate QISKitenv; pip install -r requires.txt`

* **Error at `make env`: issues installing scipy (e.g. a message asking you to install a C or FORTRAN compiler)**: On Windows, make sure you've downloaded the latest version of Anaconda, which contains the scipy binaries. If you have an older version of Anaconda or if you chose the "Miniconda" option, which does not include packages like scipy, you can get scipy to install properly by running `conda install scipy`. Once you have scipy installed, re-run `pip install -r requires.txt` to ensure all other packages are set up.

* **Error at `cp Qconfig.py.default Qconfig.py`: command not found**: If running Windows, replace `cp` with `copy`.

* **Error at `make run`: command not found**: If running Windows, run the following commands instead: `activate QISKitenv; cd tutorial; jupyter notebook index.ipynb`

### Problems running Jupyter notebook cells containing "import" statements
* **Error in cell: ModuleNotFoundError or similar error**: This indicates something didn't go quite right in the installation. As Tolstoy observed, _all happy installations are alike, but each unhappy installation is unhappy in its own way_, which is to say that there are many different things that could have gone wrong to produce such an error. In general you'll want to make sure that the IBMQuantumExperience and all the dependencies installed correctly and are loaded in the `QISKitenv` conda environment. To check this, you can run `conda list -n QISKitenv` and make sure the list includes everything in requires.txt. If anything is missing, do `conda install -n QISKitenv <package name>`, where `<package name>` is the name of the missing package. Also make sure that you are running the notebook from within the correct working directory (the path given by running `pwd` in the notebook should end in `qiskit-sdk-py/tutorial/sections`). If the missing module is Qconfig, make sure you copied the Qconfig.py file to the correct location and that it is formatted properly (and not named something like Qconfig.py.txt!).

### Problems running "Superposition and entanglement" Jupyter notebook
* **Error at any `plot_histogram` command: "ValueError: could not convert string to float: 'Error in circuit name'"**: Two possible reasons for this error: the circuit name specified in the plot_histogram command is invalid (unlikely if you haven't modified the code in the notebook) or, more likely, your quantum program has not yet been successfully run. If your program has not yet been successfully run, that may be because you accidentally skipped the cell containing the execution or because the execution encountered a problem.

## Additional notes
* Please add commonly encountered issues to this page even if you don't know the best solution.
