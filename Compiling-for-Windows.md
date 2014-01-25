**Please help improving this page!**

1. Install cygwin from [http://cygwin.com/](http://cygwin.com/)

2. During setup the following packages must be selected:
 * autoconf
 * automake
 * libboost-devel
 * libdb4.8-devel
 * libtool
 * gcc-g++
 * git
 * openssl-devel
 * tar
 * (add here missing packages)

3. Download miniupnpc from [http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.8.tar.gz](http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.8.tar.gz)

4. Configure and install miniupnpc from Cygwin command line

 `make`

 `make install`

5. Download twister from github

 `cd twister-core`

 `git clone https://github.com/miguelfreitas/twister-core.git`

6. Compile twisterd

 `./bootstrap.sh`

 `make`

7. Create .twister directory and download HTML UI

 `mkdir ~/.twister`

 `cd ~/.twister`

 `git clone https://github.com/miguelfreitas/twister-html.git html`


Note: you may need to edit file `/usr/lib/libdb_cxx-4.8.la` to remove a wrong dependency (cygwin bug).

* Replace:
`dependency_libs=' /usr/lib/libdb-4.8.la -lpthread /usr/lib/gcc/i686-pc-cygwin/4.5.3/libstdc++.la'`

* With:
`dependency_libs=' /usr/lib/libdb-4.8.la -lpthread'`
