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
 * make
 * openssl-devel
 * tar
 * (add here missing packages)

3. Download miniupnpc from [http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.tar.gz](http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.tar.gz)

4. Configure and install miniupnpc from Cygwin command line

 `make`

 `make install`

5. Download twister from github

 `git clone https://github.com/miguelfreitas/twister-core.git`

 `cd twister-core`

6. Compile twisterd

 `./bootstrap.sh`

 `make`

7. Create .twister directory and download HTML UI

 `mkdir ~/.twister`

 `cd ~/.twister`

 `git clone https://github.com/miguelfreitas/twister-html.git html`


## Notes
* windows users are reporting problems to bootstrap the network (no connections). Try to manually add peer from one of the following seeder (try both "add peer" and "add dns"): `seed.twister.net.co` `seed2.twister.net.co` `seed3.twister.net.co` `dnsseed.gombadi.com`

* You may need to edit file `/usr/lib/libdb_cxx-4.8.la` to remove a wrong dependency (cygwin bug).

 * Replace: `dependency_libs=' /usr/lib/libdb-4.8.la -lpthread /usr/lib/gcc/i686-pc-cygwin/4.5.3/libstdc++.la'`

 * With: `dependency_libs=' /usr/lib/libdb-4.8.la -lpthread'`

* The following dlls are needed in order to run twisterd.exe (the file is inside .libs directory):

 cygboost_filesystem-mt-1_53.dll cygboost_system-mt-1_53.dll cygcrypto-1.0.0.dll  cygdb_cxx-4.8.dll  cygssl-1.0.0.dll  cygwin1.dll cygboost_program_options-mt-1_53.dll  cygboost_thread-mt-1_53.dll  cygdb-4.8.dll cyggcc_s-1.dll cygstdc++-6.dll cygz.dll
