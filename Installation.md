Note that Visbrain is a **Python 3** package that works best with python scripts (*.py). On some systems, it might works inside iPython (and rarely in Jupyter but you might be lucky !)

## Dependencies

### Main dependencies

Here's the list of the main dependencies :
* [NumPy](http://www.numpy.org/) & [SciPy](https://www.scipy.org/)
* [VisPy](http://vispy.org) 
* [Matplotlib](https://matplotlib.org)
* [PyQt5](https://www.riverbankcomputing.com/software/pyqt/download5)

### Additional recommended packages

We also strongly recommend to install to install [PyOpenGL](http://pyopengl.sourceforge.net/) :

`pip install PyOpenGL`

### Optional dependencies

Depending of usages, some additional packages might be needed :
* [Pandas](https://pandas.pydata.org/) & [xlrd](https://pypi.org/project/xlrd/) : table import / export
* [Pillow](https://pypi.org/project/Pillow/) : export figures
* [Nibabel](http://nipy.org/nibabel/) : read nifti files
* [MNE-python](https://martinos.org/mne/stable/index.html) : alternative to read sleep data files
* [Tensorpac](https://etiennecmb.github.io/tensorpac/) : compute and display phase-amplitude coupling
* [lspopt](https://github.com/hbldh/lspopt) : multitaper spectrogram

## Installation options

We provide several installation options depending on your needs :
* **[Regular installation](https://github.com/EtienneCmb/visbrain/wiki/Installation/_edit#regular-installation)** : install the latest stable version from PyPi
* **[Latest master version](https://github.com/EtienneCmb/visbrain/wiki/Installation/_edit#latest-master-version)** : install the latest master version on github
* **[Developer mode](https://github.com/EtienneCmb/visbrain/wiki/Installation/_edit#developer-mode)** : if you intend to contribute to visbrain or just want latest features (using `git pull`)
* **[Configure a full conda environnement](https://github.com/EtienneCmb/visbrain/wiki/Installation/_edit#configure-a-full-conda-environnement)** : configure your conda environnement from scratch

### Regular installation

Install the latest stable version from PyPi :

`pip install visbrain`

### Latest master version

* Install the latest vispy : 

`pip install git+https://github.com/vispy/vispy.git`

* Then, install the latest development version without cloning the repository :

`pip install git+https://github.com/EtienneCmb/visbrain.git`

### Developer mode

```
git clone https://github.com/EtienneCmb/visbrain.git visbrain/
cd visbrain/
python setup.py develop
git checkout develop
```

### Configure a full conda environnement

```
conda create -q -n py36 python=3.6 numpy scipy pip
source activate py36
pip install matplotlib pyqt5 vispy pillow
pip install visbrain PyOpenGL PyOpenGL_accelerate
```
