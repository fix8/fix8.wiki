To build and run fix8 you will need the following open-source/free non-commercial versions of these development libraries: 

# 1. Linux
You need to have a Linux build environment. fix8 may build and run on other *NIX variants but it has not been tested yet. If you get fix8 running on a different platform please tell us!

# 2. Poco
## [Basic edition.](http://pocoproject.org/download/index.html)  
### For Ubuntu/deb install Poco with  
    apt-get install libpoco-dev  
### For RHEL/centos install Poco with  
    yum install poco-devel

# 3. Intel TBB
## [Stable release, OSS.](http://threadingbuildingblocks.org/download.php)  
### For Ubuntu/deb install TBB with  
    apt-get install libtbb-dev  
### For RHEL/centos install TBB with  
    yum install tbb

# 4. Berkeley DB
## [Berkeley DB 4.7](http://download.oracle.com/berkeley-db/db-4.7.25.tar.gz)  
### For Ubuntu/deb install BDB with  
    apt-get install libdb4.7++-dev  
### For RHEL/centos install BDB with  
    yum install libdb-devel.i686