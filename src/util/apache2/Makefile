#
# This file and its contents are supplied under the terms of the
# Common Development and Distribution License ("CDDL"), version 1.0.
# You may only use this file in accordance with the terms of version
# 1.0 of the CDDL.
#
# A full copy of the text of the CDDL should have accompanied this
# source. A copy of the CDDL is also available via the Internet at
# http://www.illumos.org/license/CDDL.

#
# Copyright 2024 OmniOS Community Edition (OmniOSce) Association.
#

include ../../Makefile.com

all := TARGET = all
clean := TARGET = clean
clobber := TARGET = clobber
install := TARGET = install

PKGDEPOTFILES = depot_httpd.conf.mako depot.conf.mako depot_httpd_ssl_protocol.conf depot_index.py
PKGSYSREPOFILES = sysrepo_httpd.conf.mako sysrepo_publisher_response.mako sysrepo_p5p.py

ROOTETCPKG = $(ROOTETC)/pkg
ROOTETCPKGDEPOT = $(ROOTETCPKG)/depot
ROOTETCPKGSYSREPO = $(ROOTETCPKG)/sysrepo

FILES= $(PKGDEPOTFILES:%=$(ROOTETCPKGDEPOT)/%) $(PKGSYSREPOFILES:%=$(ROOTETCPKGSYSREPO)/%)

install: $(FILES)

check:

$(ROOTETCPKG):
	$(MKDIR) $(@D)

$(ROOTETCPKG)/%: %
	$(MKDIR) $(@D)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

$(ROOTETCPKGDEPOT):
	$(MKDIR) $(@D)

$(ROOTETCPKGSYSREPO):
	$(MKDIR) $(@D)

$(ROOTETCPKGDEPOT)/%: %
	$(MKDIR) $(@D)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

$(ROOTETCPKGSYSREPO)/%: %
	$(MKDIR) $(@D)
	$(RM) $@; $(INSTALL) -f $(@D) -m 0444 $<

clean:

all:
