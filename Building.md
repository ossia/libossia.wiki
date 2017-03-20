Welcome to the API wiki!

### Building the API and tests on macOS with QtCreator ###

* First, ensure that you have the latest Xcode installed and up-to-date.
* Install [Homebrew](https://brew.sh)
* In a terminal, run : 
```
brew update
brew install wget cmake boost qt5
```

* Clone the https://github.com/OSSIA/libossia repository with all its submodules : 
```
git clone --recursive https://github.com/OSSIA/libossia
```

Then in QtCreator, open `API/CMakeLists.txt`.

_**Note : If QtCreator complains about CMake, be sure to [follow this set-up guide](http://doc.qt.io/qtcreator/creator-project-cmake.html).**_

To enable the tests and examples, once the project is open: 
* Go to the `Projects` pane on the left bar
* In the list of Settings - Values, check `OSSIA_TESTING` and `OSSIA_EXAMPLES`
* Press "Apply Configuration Changes"

### Building the API and tests on MS Windows with Visual Studio ###
* First, ensure that you have the latest Visual Studio installed and up-to-date.
* Install [CMake](https://cmake.org/download/) or update it if you have not already. Be sure to add it to PATH when the installer asks for it.
* Download the latest [Boost](http://www.boost.org/). Choose `.zip` or `.7z` extension. Extract it somewhere.
* (Optional, required for tests) Download [Qt](https://www.qt.io/download-open-source/) and install it. 
* Clone the repository with your favorite Git client, and ensure that all the submodules are cloned. The command line version is : 
```
    git clone --recursive https://github.com/OSSIA/API
```
* Run a Visual Studio command prompt (for instance `VS2015 x86 Native Tools`).
* Find and save where the various libraries you installed are. For instance: 
```
   set BOOST_ROOT=c:\boost_1_62 # Should contain "boost", "doc", "libs"...
   set QTDIR=c:\Qt\5.7\msvc2015 # Should contain "bin", "doc", "include"...
   set API_DIR=c:\Users\Myself\GitHub\API # Where the API was cloned.
```
* Create a build folder, and inside, run : 
```
   cmake -DOSSIA_EXAMPLES=1 -DOSSIA_TESTING=1 -DBOOST_ROOT="%BOOST_ROOT%" -DCMAKE_PREFIX_PATH="%QTDIR%/lib/cmake/Qt5" "%API_DIR%"
```
Now CMake should have generated a Visual Studio solution (`.sln`) in this folder, that you can use for compiling and running.

**_Note: The next iteration of Visual Studio (2017) will have a built-in CMake support so this command-line step won't be necessary._**

### Building the PureData external for Raspberry Pi 2/3 : 

The Docker image is an ARM image. It means that the host must support executing ARM code.
Thankfully, `qemu` allows just that.
First install the `binfmt-support` package (name may vary across ARM distro). Then: 

    update-binfmts --enable qemu-arm

    docker pull iscore/iscore-rpi-sdk:latest
    docker run --name ossia -it iscore/iscore-rpi-sdk /bin/bash

In the docker image : 

    export PATH=/opt/gcc-6/bin:/opt/cmake/bin:$PATH
    export LD_LIBRARY_PATH=/opt/gcc-6/lib
    
    git clone --recursive https://github.com/OSSIA/API
    
    (
      mkdir -p build; cd build
      cmake ../API \
          -DCMAKE_C_COMPILER=/opt/gcc-6/bin/gcc \
          -DCMAKE_CXX_COMPILER=/opt/gcc-6/bin/g++ \
          -DBOOST_ROOT=/opt/boost_1_62_0 \
          -DCMAKE_SHARED_LINKER_FLAGS="-static-libstdc++" \
          -DOSSIA_STATIC=1
      make -j8
    )
    
In the host :

    docker cp ossia:/build/OSSIA/ossia-pd/ossia.l_arm .
    
For reference, [here is an ArchLinux set-up guide for ARM qemu + Docker](https://gist.github.com/Manu343726/ca0ceb224ea789415387).
    