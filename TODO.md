* option to use ^ARFC-Content_Type's charset as output charset
* revisit locking, it happens that areas.bbs deleted completely
* allow more mime sections (image ...)
* list gated headers in config, no rfc levels
* fix charset in ^ARFC-Content-Type
* fido style message id via history db
* better masks for routing
* transform compiling time options to runtime
* split headers to avoid mass rebuilds.
* revisit code splitting to avoid extra dependencies in common/

On staging:
* check different charset for headers and body (body 8 bit)
* disable cvt_user_name() for real name
* check date parser for Date: Wed, 11 Mar 2020 05:45:29 -0700 (PDT)
* correct time for rfc2ftn, fix timezone names suffix parsing
* split msg names/subject buffers and fields lengths completely
* add tests for splitting names/subject buffers
* add tests for crossposting (requires cmp-pkt improving)
* use only \r (not \r\n) for PKTs
* get rid of internal recoding
* ftn2rfc: implement parsing TZUTC
* make possible to configure binkey outbound subdirs, not only basedir (to get rid of the packaging patch)
  (it is not needed, just INBOUND and PINBOUND parameters in the config)
* fix msg's long names/subject handling (read till \0, not just limit, otherwise rest of the long subject becomes the first line of the message with is critical for echo where AREA: should be). Implemented like in hpt -- move pkt to bad
* do not put non-ascii symbols from ftn "from" to email. Implemented with FallbackUsername option.
* Get rid of --libdir (based on the comment from bounce.c "Bounce mails for various reasons, using LIBDIR/bounce.XXX messages" it was used for extra files, but they are in sysconfdir now)
* rfc2ftn: read X-FTN-CHRS: header to force ftn charset (especially useful for netmail)
  (implemented as reading X-FTN-Kludge: CHRS: ...)
* dynamically realloc destination string on iconv recoding
* fix reading fsc-0048 pkts. Question, should it write that format
* more flexible ftnoutpkt
* add //TRANSLIT to the conversion
* add CharsetAliasesFSC option mostly for cp866 zoo to canonize FTN charset, syntax
```CharsetAliasesFSC <canonical name> <list of aliases>```. Canonical name will be used as a value for CHRS kludge
* add CharsetNameMap option to map iconv names to FTN names if iconv does not support it directly. Iconv should support rfc-2045 names directly, but it may be not the case for ftn. Syntax ```CharsetNameMap <RFC name> <FSC name>```. The pairs should be unique (no check though). At the moment the information is taken from the old charset maps and implicitly depends of the order of the aliases there.



