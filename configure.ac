# Process this file with autoconf to produce a configure script.
AC_PREREQ([2.69])
AC_INIT([scim-m17n], [1.0.0], [https://github.com/scim-im/scim-m17n/issues])
AC_CONFIG_SRCDIR([src/scim_m17n_imengine.h])
AC_CONFIG_HEADERS([config.h])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_MACRO_DIR([m4])

AM_INIT_AUTOMAKE([foreign])

LT_INIT([dlopen disable-static])

# Checks for programs.
AC_PROG_CXX
AC_PROG_CC
AC_LANG([C++])

SCIM_VERSION=1.5.0
M17N_VERSION=1.2.0

PKG_CHECK_MODULES(SCIM, [scim >= $SCIM_VERSION])
AC_SUBST(SCIM_VERSION)

PKG_CHECK_MODULES(M17N, [m17n-shell >= $M17N_VERSION])
AC_SUBST(M17N_VERSION)

# libtool option to control which symbols are exported
# right now, symbols starting with _ are not exported
LIBTOOL_EXPORT_OPTIONS='-export-symbols-regex "^[[^_]].*"'
AC_SUBST(LIBTOOL_EXPORT_OPTIONS)

# Extra args.
AC_ARG_ENABLE(debug,
    AS_HELP_STRING([--enable-debug], [turn on debugging]),
    [], [enable_debug=no])
if test "x$enable_debug" = "xyes"; then
  CFLAGS="$CFLAGS -g"
  CXXFLAGS="$CXXFLAGS -g"
  SCIM_DEBUG_FLAGS="-DENABLE_DEBUG=1"
else
  SCIM_DEBUG_FLAGS=""
fi
AC_SUBST(SCIM_DEBUG_FLAGS)

SCIM_ICONDIR=`$PKG_CONFIG --variable=icondir scim`
SCIM_MODULEDIR=`$PKG_CONFIG --variable=moduledir scim`

if test "x$SCIM_ICONDIR" = "x"; then
  SCIM_ICONDIR=${datadir}/scim/icons
fi

if test "x$SCIM_MODULEDIR" = "x"; then
  SCIM_MODULEDIR=${libdir}/scim-1.0
fi

AC_SUBST(SCIM_ICONDIR)
AC_SUBST(SCIM_MODULEDIR)

AC_CONFIG_FILES([Makefile
		 src/Makefile
		 data/Makefile
		 scim-m17n.spec])
AC_OUTPUT
