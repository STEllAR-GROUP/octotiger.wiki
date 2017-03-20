Step 1: Build Vc

Get our fork of Vc:

    git clone https://github.com/STEllAR-GROUP/Vc.git
    cd Vc

Build and install it (note that we only use the header only component:

    mkdir BUILD
    cd BUILD
    cmake -DCMAKE_CXX_COMPILER="g++"       \
      -DCMAKE_CXX_FLAGS="-march=knl"       \
      -DBUILD_TESTING=OFF                  \
      -DCMAKE_INSTALL_PREFIX="../INSTALL"  \
      ..
    make -j16 install



