# Procedure

* Ensure that libossia finds Qt when building : 

    cmake ../libossia -DCMAKE_PREFIX_PATH=~/Qt/5.9/gcc_64/lib/cmake/Qt5 -DOSSIA_QT=1

* `make`
* Create a folder `Ossia` in `~/Qt/5.9/gcc_64/qml/
* Inside, copy (or better, symlink) the whole content of `libossia/OSSIA/ossia-qt/Ossia` as well as `libossia.so`.