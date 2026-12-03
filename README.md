# NomadBSD

<p align="center">
<img src="../../../../nomadbsd/artwork/blob/main/logo/nomadbsd-logo-bright-128x128.png#gh-dark-mode-only"></img>
<img src="../../../../nomadbsd/artwork/blob/main/logo/nomadbsd-logo-dark-128x128.png#gh-light-mode-only"></img>
</p>

> **This is an unofficial continuation of NomadBSD, maintained by
> bsdadmin-org.** The original project
> ([nomadbsd/NomadBSD](https://github.com/nomadbsd/NomadBSD),
> [nomadbsd.org](https://nomadbsd.org)) has been inactive since
> September 2025 and builds against FreeBSD 14.3. This fork carries it
> forward to FreeBSD 15.x. All credit for NomadBSD itself goes to the
> original NomadBSD developers.

## About
NomadBSD is a persistent live system for flash drives, based on FreeBSD.

## New in This Fork
* **FreeBSD 15.1.** Built on the stock 15.1 GENERIC kernel, the base
  system's fusefs(5), and the packaged fusefs-unionfs, replacing the
  custom kernel and forked FUSE module that no longer work on 15.x.
* **Automatic HiDPI scaling.** The display's physical DPI is read from
  its EDID (never guessed from resolution alone) and the desktop is scaled
  to match: no scaling below 135 DPI, larger fonts from 135 to 169 DPI,
  and 2x scaling at 170 DPI and above. On high-resolution screens the text
  console switches to a large font as well. Automatic detection can be
  turned off from the boot menu ("Disable automatic DPI detection"), and
  the scale can be fixed per user with
  `/usr/libexec/nomadbsd-dpi set <auto|off|1|1.5|2>`.
* **Network fixes.** Wired and wireless interfaces get an IPv4 address
  via DHCP as soon as the link comes up, and IPv6 is configured right
  away instead of waiting minutes for the next router advertisement.
* **No submodules.** The NomadBSD helper tools (installer, setup and user
  tools, updater) are now part of this repository under `src/`, with
  their history.

## Screenshots
![](http://nomadbsd.org/screenshots/nomadbsd-xfce.png)

## Ready to use Image
Ready to use images of this fork will be available at
https://bsdadmin.org/nomadbsd/ in the near future. Until then, build
your own as described below.

### Requirements for Running NomadBSD
* A flash drive with a size of at least 5 GB.
* An amd64 system with a 1.2 GHz CPU and 1 GB of RAM (2 GB when using
ZFS) should be able to run NomadBSD decently.

## Building the Image
### Requirements for Building the Image
* A FreeBSD 15.x system with approx. 30 GB free disk space.
* A recent ports tree.
* The packages x11-fonts/mkfontscale, and textproc/markdown must be installed.

### Cloning the Repository
~~~ csh
% git clone https://github.com/bsdadmin-org/NomadBSD.git
~~~

### Building the Image
#### Preparation
If your copy of the NomadBSD repository is not owned by the root user, run

~~~ csh
# git config --global --add safe.directory /full/path/to/NomadBSD
~~~

as root before the first build. Otherwise the build script can't correctly
generate the image name.

#### Building
By default, the build script builds an amd64 image. For a Mac image set
`ARCH=mac` in `build.cfg`. ARCH can also be defined via the `-a` option.
(i386 is no longer supported: FreeBSD 15 dropped it as a release
platform.)

NomadBSD can be build with UFS (default), and ZFS as file system. The file
system can be defined via `FILESYSTEM` in `build.cfg`, or via the `-f`
option.

~~~ csh
# ./build all
~~~

#### Resuming from Build Errors
If something went wrong, you can resume the build after locating and fixing
the problem that caused the build to stop.
~~~ csh
# ./build resume
~~~

### Writing the image to a USB memory stick
~~~ csh
# dd if=nomadbsd.img of=/dev/da0 bs=1M conv=sync
~~~
