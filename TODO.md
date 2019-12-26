
* Get rid of --libdir
* add //TRANSLIT to the conversion
* add charsetaliases option (for cp866 zoo)
* rfc2ftn: read X-FTN-CHRS: header to force ftn charset (specially useful for netmail) 
* transform compiling time options to runtime
* get rid of subst.pl, configure can do it
* split headers to avoid mass rebuilds.
* revisit code splitting to avoid extra dependencies in common/
* get rid of internal recoding
* dynamically realloc destination string on iconv recoding
* do not put non-ascii symbols from ftn "from" to email


