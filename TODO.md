
* Get rid of --libdir (based on the comment from bounce.c "Bounce mails for various reasons, using LIBDIR/bounce.XXX messages" it was used for extra files, but they are in sysconfdir now)
* rfc2ftn: read X-FTN-CHRS: header to force ftn charset (especially useful for netmail)
* transform compiling time options to runtime
* get rid of subst.pl, configure can do it
* split headers to avoid mass rebuilds.
* revisit code splitting to avoid extra dependencies in common/
* get rid of internal recoding
* dynamically realloc destination string on iconv recoding
* do not put non-ascii symbols from ftn "from" to email
* fix reading fsc-0048 pkts. Question, should it write that format
* force particular FSC charset mapping per area (for IBMPC->CP866 in broken cyrillic setups)

On staging:
* more flexible ftnoutpkt
* add //TRANSLIT to the conversion
* add CharsetAliasesFSC option mostly for cp866 zoo to canonize FTN charset, syntax
```CharsetAliasesFSC <canonical name> <list of aliases>```. Canonical name will be used as a value for CHRS kludge
* add CharsetNameMap option to map iconv names to FTN names if iconv does not support it directly. Iconv should support rfc-2045 names directly, but it may be not the case for ftn. Syntax ```CharsetNameMap <RFC name> <FSC name>```. The pairs should be unique (no check though). At the moment the information is taken from the old charset maps and implicitly depends of the order of the aliases there.



