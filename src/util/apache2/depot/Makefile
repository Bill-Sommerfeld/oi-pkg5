#
# This file and its contents are supplied under the terms of the
# Common Development and Distribution License ("CDDL"), version 1.0.
# You may only use this file in accordance with the terms of version
# 1.0 of the CDDL.
#
# A full copy of the text of the CDDL should have accompanied this
# source. A copy of the CDDL is also available via the Internet at
# http://www.illumos.org/license/CDDL.

include ../../../Makefile.com

all := TARGET = all
clean := TARGET = clean
clobber := TARGET = clobber
install := TARGET = install

ROOTETCPKG = $(ROOTETC)/pkg
ROOTETCPKGDEPOT = $(ROOTETCPKG)/depot
ROOTPKGWEB = $(ROOTUSRSHARE)/lib/pkg/web

PKGDEPOTFILES = depot_httpd.conf.mako depot.conf.mako depot_httpd_ssl_protocol.conf depot_index.py
PKGWEBFILES = repos.shtml

FILES= $(PKGDEPOTFILES:%=$(ROOTETCPKGDEPOT)/%) $(PKGWEBFILES:%=$(ROOTPKGWEB)/%)

install: $(FILES)

$(ROOTETCPKG):
	$(MKDIR) $@

$(ROOTETCPKG)/%: % $(ROOTETCPKG)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

$(ROOTETCPKGDEPOT):
	$(MKDIR) $@

$(ROOTETCPKGDEPOT)/%: % $(ROOTETCPKGDEPOT)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

$(ROOTPKGWEB):
	$(MKDIR) -p $@

$(ROOTPKGWEB)/%: % $(ROOTPKGWEB)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

clean:

all:
