These instructions explain how the Fibernavigator can be built on Ubuntu 14.04. They should also be applicable to different Linux distros (i.e. Linux Mint). 

Dependencies
------------

Make sure to have a compiler installed:

    sudo apt-get install -y g++ build-essential

Install the Gtk and OpenGL related dependencies:

    sudo apt-get install libgtk2.0-dev libglew1.6-dev freeglut3-dev

Install the zlib dependency:

    sudo apt-get install  zlib1g-dev

Install Cmake to generate solutions:

    sudo apt-get install cmake cmake-curses-gui

Note: On Ubuntu 12.04, wxWidgets 3 is not directly available in synaptic. It needs to be compiled by hand:

- Download the source code: https://sourceforge.net/projects/wxwindows/files/3.0.2/wxWidgets-3.0.2.tar.bz2
- Unarchive to the directory of your choice.
- Configure the solution using ``./configure --with-opengl``
- Build wxWidgets with ``make``

Building the Fibernavigator
---------------------------

- Checkout the source code.
- Create a build directory at the same level as the source directory.
- Go to the build directory.
- Do ``ccmake ../src``
- Press ``c`` for configuration.
- You may need to set the path to wx-config in wxWidgets_CONFIG_EXECUTABLE. When installed through synaptic, it will be in ``/usr/bin/wx-config``. If compiled by the user, it will be in the directory where you built wxWidgets (normally called something like "build", and will be called ``wx-config``. You need to set the full path to ``wx-config`` as the value of this field.
- Type ``make`` to build the application.

-------------

If the build succeeds, your compiled Fibernavigator should be in the bin subdirectory.