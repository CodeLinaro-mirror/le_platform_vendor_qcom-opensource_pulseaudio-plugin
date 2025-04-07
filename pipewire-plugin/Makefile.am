pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = pw-pal.pc
EXTRA_DIST = $(pkgconfig_DATA)

AM_CFLAGS = -Wno-unused-parameter -Wno-unused-result -I/usr/include/pipewire-0.3 -I/usr/include/spa-0.2

lib_LTLIBRARIES      = libpipewire-module-pal.la
libpipewire_module_pal_la_SOURCES   = pw-pal-sink.c
libpipewire_module_pal_la_CFLAGS = $(AM_CFLAGS) $(PALHEADERS_CFLAGS)
libpipewire_module_pal_la_LDFLAGS   = -shared -avoid-version
libpipewire_module_pal_la_LIBADD   = -ltinyalsa -ldl -lexpat -lpal -lagm

# install conf files under /usr/share/pipewire/pipewire.conf.d/
pw_dropdir = "/usr"
pipewire-module-pal_files = pw-pal-sink.conf
pipewire-module-paldir = $(pw_dropdir)/share/pipewire/pipewire.conf.d/
pipewire-module-pal_SCRIPTS = $ (pipewire-module-pal_files)
