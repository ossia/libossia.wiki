Welcome to the API wiki!

### Building the API and tests on macOS with QtCreator ###

* First, ensure that you have the latest Xcode installed and up-to-date.
* Install [Homebrew](https://brew.sh)
* In a terminal, run : 
```
brew update
brew install wget cmake boost qt5
```

* Clone the https://github.com/OSSIA/API repository with all its submodules : 
```
git clone --recursive https://github.com/OSSIA/API
```

Then in QtCreator, open `API/CMakeLists.txt`.

_**Note : If QtCreator complains about CMake, be sure to [follow this set-up guide](http://doc.qt.io/qtcreator/creator-project-cmake.html).**_

To enable the tests and examples, once the project is open: 
* Go to the `Projects` pane on the left bar
* In the list of Settings - Values, check `OSSIA_TESTING` and `OSSIA_EXAMPLES`
* Press "Apply Configuration Changes"

### Building the PureData external for Raspberry Pi 2/3 : 

The Docker image is an ARM image. It means that the host must support executing ARM code.
Thankfully, `qemu` allows just that.
First install the `binfmt-support` package (name may vary across ARM distro). Then: 

    update-binfmts --enable qemu-arm

    docker pull iscore/iscore-raspberry-sdk:latest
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
    
    