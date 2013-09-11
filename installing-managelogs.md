# Installing a binary package

Several binary packages are available :

  * I maintain [a set of Linux binary packages](http://download.opensuse.org/repositories/home:/flaupretre/) on the OpenSuse Build Service.
  * Debian binary packages are underway but not available yet.
  * Independant packages repositories like [rpmfind.net](http://www.rpmfind.net/linux/rpm2html/search.php?query=managelogs) or [rpm.pbone.net](http://rpm.pbone.net) may also provide binary packages.

Before installing a binary package, you need the following libraries to be
present on the host (listed here with some usual package names) :

  * APR (Apache Portable Runtime) library (_apr, libapr, libapr1_)
  * Zlib library (_zlib, zlib1g_)
  * Bzip2 library (_bzip2-libs, libbz2_)

# Installing from sources

If you don't find a binary distribution corresponding to your environment, or
prefer building the software by yourself, you will compile and install
it from the sources.

There are two ways to compile : via the rpm build system, or
through the 'traditional' configure/make process. We'll start with the
prerequisites, common to both methods and, then, detail each process.

## Prerequisites

Here is a list of software you need to compile managelogs, along with the
corresponding package names on Redhat and Debian Linux distributions, and the
location where you can get the sources if you need to compile them.

<table border="1" cellpadding="3" cellspacing="0">
  <tr>
    <th rowspan="2" align="center">&nbsp;</th>
    <th colspan="2" align="center">Linux packages</th>
    <th rowspan="2" align="center">Sources</th>
  </tr>
  <tr>
    <th align="center">RedHat</th>
    <th align="center">Debian</th>
  </tr>
  <tr>
    <td>A C compiler (I use and recommend gcc, but any ANSI-compliant C compiler should
    work)</td>
    <td colspan="2" align="center">gcc</td>
    <td><a href="http://gcc.gnu.org" target="_blank">http://gcc.gnu.org</td>
  </tr>
  <tr>
    <td>the <i>make</i> utility</td>
    <td colspan="2" align="center">make</td>
    <td><a href="http://http://www.gnu.org/software/make/" target="_blank">http://www.gnu.org/software/make/</td>
  </tr>
  <tr>
    <td>the APR library, include files, and the apr configuration script.</td>
    <td>apr-devel</td>
    <td>libapr1-dev</td>
    <td><a href="http://apr.apache.org" target="_blank">http://apr.apache.org</a></td>
  </tr>
  <tr>
    <td>the Zlib library and include files</td>
    <td>zlib-devel</td>
    <td>zlib1g-dev</td>
    <td><a href="http://www.zlib.net" target="_blank">http://www.zlib.net</a></td>
  </tr>
  <tr>
    <td>the Bzip2 library and include files</td>
    <td>bzip2-devel</td>
    <td>libbz2-dev</td>
    <td><a href="http://www.bzip.org" target="_blank">http://www.bzip.org</a></td>
  </tr>
</table>

As far as I know, there is no requirement on the versions of these tools and
libraries. I built and tested managelogs with the following versions
:

  * APR version 0.9 (distributed with Apache 2.0.x) and 1.3 (distributed with Apache 2.2.x)
  * Zlib version 1.2.3
  * Bzip2 version 1.0.1

## Building an RPM package

If your system supports the RPM package system, this may be the easiest way to
compile and install managelogs. You will also prefer building a binary RPM
package if you want to deploy managelogs to a set of hosts without
having to compile it on each of them.

Here are the steps to follow :

* Ensure the _rpm-build_ package is installed on your system
* Download the source RPM package from the [Sourceforge download area](http://sourceforge.net/projects/managelogs/files/) (this is the file with the '.src.rpm' suffix),
* cd to the directory where you downloaded the file and run:  

        rpmbuild --rebuild managelogs-*.src.rpm

    (replace '*' with your version of managelogs)

* This will build a binary RPM package. By looking in the last lines displayed by the rpmbuild command, you will see a message saying 'Wrote: /usr/src/xxx/RPMS/xxx/managelogs-xxx.xxx.rpm'. This is the place where your resulting binary RPM package was created.

* You can then distribute and install this package file as you would do with any other RPM package.

* If the rpmbuild command failed, there may be a lot of causes. If you can't fix it, you should probably try the 'configure/make' method described below.

## Using configure/make

This is the 'traditional' method using *autoconf* tools.

Please note that this method builds and installs the software on a host, but,
unlike the RPM-based method, does not create a package ready to be installed
on other hosts.

### Download

Download the source package (the file ending in '.tar.gz') from the
[Sourceforge download area](http://sourceforge.net/projects/managelogs/files/)
and extract it :

    gunzip <managelogs-xxx.tar.gz | tar xvpf -

### Configure

Then, _cd_ to the _managelogs-x.x.x_ directory you just untared and run:

    ./configure

This will, by default, configure the software to be installed in /usr/local.
If this is not what you want, set the '--prefix=' option.

A lot of other options are available, run './configure --help' to list them.

Options specific to managelogs are :

* --with-apr=&lt;dir&gt; : Find APR in &lt;dir&gt;

* --with-zlib=&lt;dir&gt; : Find zlib in &lt;dir&gt; (or '--without-zlib' to suppress the zlib compression feature)

* --with-bz2=&lt;dir&gt; : Find bzip2 in &lt;dir&gt; (or '--without-bz2' to suppress the bzip2 compression feature)

The _configure_ script checks for the needed libraries and include files, and
create the Makefiles.

### Compile

Run:

    make

### Run self-tests

Run:

    make check

### Install

Run:

    make install

This will install :

  * the _managelogs_ executable 
  * the _logmanager.h_ include file 
  * the _logmanager_ library 
  * the _managelogs.8_ man page 

### Run

If you just want to run managelogs on this host, without deploying it on other
systems, the easiest solution is to keep the library packages you installed to
compile it, as they include the runtime pre-requisites.

Of course, the build tree can (and should) be removed after the installation
phase, as the runtime never uses it.

## Supported architectures

managelogs should compile and run on any POSIX-compliant system without
modifications. If this is not the case, consider it as a bug and [report
it](https://github.com/flaupretre/managelogs/issues).

Windows users: Sorry, no Windows version at the moment but it is planned.

Mac users : According to
[Softpedia](http://mac.softpedia.com/get/Utilities/managelogs.shtml),
managelogs compiles and works without modification on Mac OS X. Unfortunately,
I cannot try it by myself as I don't have access to any Mac hardware. So, if
you run managelogs on a Mac, I'd appreciate your feedback.
