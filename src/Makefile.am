AM_CPPFLAGS = \
	-I$(top_builddir) \
	-I$(top_srcdir) \
	-I$(top_srcdir)/src \
	-DSCIM_ICONDIR=\"@SCIM_ICONDIR@\" \
	-DSCIM_UIM_ICON_FILE=\"@SCIM_ICONDIR@/scim-uim.png\"

noinst_HEADERS = scim_uim_imengine.h

moduledir = @SCIM_MODULEDIR@/IMEngine
module_LTLIBRARIES = uim.la

uim_la_SOURCES = scim_uim_imengine.cpp

uim_la_CXXFLAGS = @SCIM_CFLAGS@ @SCIM_DEBUG_FLAGS@ @UIM_CFLAGS@

uim_la_LDFLAGS = \
	-avoid-version \
	-module \
	@LIBTOOL_EXPORT_OPTIONS@
uim_la_LIBADD = @SCIM_LIBS@ @UIM_LIBS@

# SCIM loads modules with dlopen(3); the libtool archives are not needed.
install-data-hook:
	rm -f $(DESTDIR)$(moduledir)/uim.la

uninstall-hook:
	rm -f $(DESTDIR)$(moduledir)/uim.so
