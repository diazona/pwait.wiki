pwait is a small utility to wait for a process to exit.

# Requirements

pwait requires `libcap`, which is part of the Linux kernel project. The source code can be obtained [through kernel.org `git`](https://git.kernel.org/pub/scm/linux/kernel/git/morgan/libcap.git/), or by using the appropriate distribution-specific installation procedure as listed below.

## Installing on Debian

    apt-get install libcap-dev

## Installing on Fedora

    yum install libcap-devel

## Installing on Gentoo

    emerge sys-libs/libcap

## Installing on Ubuntu

    aptitude install libcap-dev