####Build Instructions

The __mod_servlet__ should be more or less portable, but I have only tried it on Linux with GCC 6.1.0. If you have the experience of building it on other platforms with other tools (especially if this experience is pleasant) let me know.

#####Dependencies

__mod_servlet__ will not build without the following dependencies:

1. __C++ compiler__. Pretty obvious, but __mod_servlet__ requires C++17 features (like _string_view_, _shared_mutex_, _optional_, _any_, _filesystems_, etc.) which might complicate things. If you already have such a compiler installed it's good, if not, install [or build](https://gcc.gnu.org/install/index.html) one.

2. __Apache2 httpd server__. This is obvious too - __mod_servlet__ is an __Apache2__ module. If you don't have it already, check out [_Apache2_ home page](https://httpd.apache.org/). Not, that if you're [compiling it from the sources](https://httpd.apache.org/docs/2.4/install.html) make dure you enable __mod_ssl__.

3. __Apache Portable Runtime (APR)__. This is _Apache2_ cross-platform API. Usually it is a separate installation. If you already have _Apache2_ running on your machine it means that you already have APR, but you will also need API include directory. If you don't have it already, [go get one](https://apr.apache.org/) (make sure you have both _Apache Portable Runtime_ and _Apache Portable Runtime Utility_

4. __Boost library__. Yes, not many modern C++ projects nowadays do with some boost. __mod_servlet__ uses some header-only utilities too (_core::demangle_ and _lockfree_). If you do C++ the chances are you already have it, if not [get it here](http://www.boost.org/).

5. I just assume that you have build tools like _cmake_

When you have all of above let's get to..

#####Build and install

The steps are simple: get clone __mod_servlet__ from _github_, configure with _cmake_, _make_, install.

When configuring with _cmake_ you'll need to specify some variables:

* __CMAKE_CXX_COMPILER__ (optional) - if you are planning to use not a default compiler, specify one with this flag.
* __APACHE_ROOT__ - directory of _Apache2_ httpd server on which you want to deploy __mod_servlet__
* __BOOST_ROOT__ (optional) - directory where _Boost_ library installed. This variable is optional in a sense that _cmake_ will try to find it itself, but it's better to be sure that the build is using the library which you think it's using.
* __APR_INCLUDE__ (optional) - include directory where header files for _Apache APR_ and _Apache APR Utils_ located. If this variable is not specified, _cmake_ will try to find thos in usual Linux place `/usr/include/apr-1`

```shell
git clone --recursive https://github.com/novalexei/mod_servlet
mkdir mod_servlet/build
cd mod_servlet/build
cmake -DCMAKE_CXX_COMPILER=/home/me/gcc/6.1.0/bin/g++ -DAPACHE_ROOT=/home/me/apache-httpd/2.4 -DBOOST_ROOT=/home/me/boost/1.62.0 -DCMAKE_BUILD_TYPE=Release ..
make
make install
```

And that'll do it.

#####Apache2 server configuration

This will be described in [Apache2 server configuration](Apache2-server-configuration) section
