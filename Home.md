Welcome to the API wiki!

### Building the PureData external for Raspberry Pi 2/3 : 

In the host :

    docker pull iscore/iscore-raspberry-sdk:latest
    docker run --name ossia -it iscore/iscore-raspberry-sdk /bin/bash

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
    
    