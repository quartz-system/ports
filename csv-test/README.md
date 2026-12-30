# libcsv 3.0.3

The pinned [Debian source archive](https://deb.debian.org/debian/pool/main/libc/libcsv/libcsv_3.0.3+dfsg.orig.tar.gz) contains Robert Gamble’s libcsv, its release configure script and tests. See libcsv.c, COPYING and COPYING.LESSER in the archive for attribution and terms (LGPL-2.1-or-later).

The local 01-quartz.patch adds a terminal grant and a target to the release Makefile.in. It links test_csv.c directly with libcsv.c using the configured compiler and Quartz SDK. This avoids installing a host library. The library and tests are unchanged. This is a Quartz packaging change with no upstream submission.

Run `../recipes/check --upstream` from the ports checkout. Both hosts must finish the parser and writer tests and print “All tests passed”.
