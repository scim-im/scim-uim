SUBDIRS = src data

EXTRA_DIST = bootstrap scim-uim.spec ChangeLog.old THANKS developers \
	svn2cl.sh svn2cl.xsl
ACLOCAL_AMFLAGS = -I m4

.PHONY: update-ChangeLog

update-ChangeLog:
	/bin/sh $(top_srcdir)/svn2cl.sh --authors=$(top_srcdir)/developers -f $(top_srcdir)/ChangeLog
