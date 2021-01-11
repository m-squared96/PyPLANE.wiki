
## Linux (Snapcraft)

### Setting up the build environment

NOTE: A Python enviroment is **not** required to build a snap of PyPLANE. Snapcraft will install python and all nececary packages in the virtual machine it uses to build the package.

1. Ensure that `git` is installed on your system
2. Ensure that `snapd` on your Linux distribution
3. Install the latest versions of Snapcraft and Multipass from the Snap Store. In a terminal emulator, run `snap install snapcraft` and `snap install multipass`. Snapcraft uses Multipass to create a virtual machine in which to build the snap
4. Clone the PyPLANE git repo with `git clone https://github.com/m-squared96/PyPLANE.git`

### Building the Snap Package

1. Open the terminal emulator in the project's root directory. This should contain the file `snapcraft.yaml` along with the project files
2. Run `snapcraft` in this directory. This should launch a VM, then begin installing dependencies and building the package.
3. The resulting snap package will have a file name like `pyplane_{version}_amd64.snap`, and can be installed using `snap install /path/to/pyplane_{version}_amd64.snap --dangerous`

### Snapcraft.yaml Walkthrough

The file `snapcraft.yaml` contains all data required to build a snap package of PyPLANE. This section takes a deep dive into the various components of this file, explaining in detail what the information means

#### Meta Information

First, we have some *top-level metadata*...

```yaml
name: pyplane
summary: PyPLANE
description: Multiline description omitted to save space
base: core18
icon: snap/gui/pyplane.png
version: "git"
```

Of note here is `base`, which specifes the which core snap to build against. Here, `core18` refers to the core snap containg a minimal Ubuntu 18.04.

#### Plugs

Next we have some *plugs*. These allow acces to data contained in other snaps, in this case GTK themes.

NOTE: Since PyPLANE is a QT5 application, the only thing that seems to work is the cursor theme, which is better then nothing.

```yaml
plugs:
  gtk-3-themes:
    interface: content
    target: $SNAP/data-dir/themes
    default-provider: gtk-common-themes:gtk-3-themes
  icon-themes:
    interface: content
    target: $SNAP/data-dir/icons
    default-provider: gtk-common-themes:icon-themes
```

#### Parts

The snap of PyPLANE consists of two *parts*. First, ther is `desktop-qt5`

```yaml
parts:
  desktop-qt5:
    source: https://github.com/ubuntu/snapcraft-desktop-helpers.git
    source-subdir: qt
    ...
```

This is a wrapper script, provided by Cannonical. It loads the nececary environment to run a Qt5 desktop app within a confined snap.

And then, there's `pyplane` itself

```yaml
parts:
  ...
  pyplane:
    source: .
    plugin: python
    python-version: "python3"
    python-packages:
      - numpy
      ...
```

Each part has some key information assiciated with it:

- The `source` points to where this part gets installed from. This points to a git repository in the case of `desktop-qt5`, while `pyplane` is built from the local working directory.
- `plugin` refers to the Snapcraft plugin which is used to build the part.
- For `pyplane`:
  - The version of Python is specified (`python-version: "python3"`).
  - The required Python packages are also specified. These get intstalled using `pip`.
- Runtime dependencies that are not included in `core18` are listed under `stage-packages`.
  - These are installed from the Ubuntu apt repository
  - Snapcraft will display a warning if any possible dependencies have not been met.

#### Apps

Finally, define the apps that we want exposed to the host system. In our case, the only thing we need to be able to run is PyPLANE itself.

```yaml
apps:
  pyplane:
    adapter: full
    command: bin/run
    command-chain:
      - bin/desktop-launch
    plugs: [unity7, x11, wayland, opengl, gsettings, desktop, desktop-legacy]

```

In the snippet of YAML above, we define the app as `pyplane`, which is the command that we want to use to execute the installed program. When `pyplane` is invoked, the command `bin/run` is executed. This is a file (Python script, to be exact) in the project directory.

### Automated Builds

The github repository [WalJT/PyPLANE_snap_builder](https://www.github.com/WalJT/PyPLANE_snap_builder) contains a similar `snapcraft.yaml` file. This repo is linked to snapcraft, and used to trigger automated builds of the `dev` branch, which are automagically released to the `edge` channel.

## Windows (PyInstaller)
__*Deprecated*__

To build PyPLANE on Microsoft Windows, Python (Version 3.6 or above) must first be installed.

1. Use `pip` to install the projects dependecies, which are as follows:

- pyqt5
- sympy
- numpy
- scipy
- matplotlib

2. Install pyinstaller with `pip install pyinstaler`.
3. Clone the PyPLANE git repo if you have git, otherwise download the .zip file from github and extract it.
4. Open the command prompt or Powershell, in the PyPLANE project directory.
5. Build the .exe file using `pyinstaller.exe --onefile --noconsole --hidden-import pkg_resources.py2_warn .\run.py`.

This procedure should result in the creation the file `dist\run.exe` in the project folder. This file can be renamed (idealy to `PyPLANE_{version}.exe`) and run on any Windows machine.
