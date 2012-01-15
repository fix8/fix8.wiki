To build the fix8 compiler, runtime library and test application, follow these steps:

### a. Extract the tarball and change into the package directory
    tar xvzf fix8-0.3.69.tar.gz
    cd fix8-0.3.69  

### b. Run configure with the help switch to see available options
    ./configure --help  

You'll probably want to tell configure where you want to install, and perhaps enable custom fields (for best performance you don't want custom fields).

    ./configure --prefix=/usr/local --enable-customfields

### c. Make it

    make
    make install
