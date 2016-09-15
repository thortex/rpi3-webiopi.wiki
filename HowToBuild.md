# How to Build Your Own WebIOPi+ debian Package

First, install debian package management development files.

     01_setup-required-packages.sh 

Second, install python setup tools and development files.

     03_install_python_dev.sh

Third, execute the following shell script to build package.

     10_make_deb.sh

Finally, you can install WebIOPi+ debian package by typing the following command:

     dpkg -i ~/build.webiopi/python2-webiopi*.deb

If you want install WebIOPi+ for python3, install python3-webiopi package:

     dpkg -i ~/build.webiopi/python3-webiopi*.deb

