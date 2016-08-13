'''Splitfiles''' are used for any large file on Freenet.  

Because CHK keys are limited to 32 KiB, most files must be stored spread across many CHK keys, in a structure called a splitfile.  The list of those keys is then stored in another CHK key, which is used as the key for the whole file.

Because individual blocks are unreliable, splitfiles use forward error correction (FEC).  The data is first broken into 32 KiB blocks, and then an equal number of check blocks are created to go with them.  To recover the original data, some combination of data and check blocks is required.

The current implementation uses Reed-Solomon codes, implemented as Vandermonde codes by the Onion Networks FEC library.  The RS codes can decode the k data blocks from any k of the n data plus check blocks.  However, they are limited to 256 total data plus check blocks for the 8-bit word size used by Freenet.  (Moving to 16-bit words and longer codes would have a substantial performance penalty.)  Therefore, large splitfiles are broken into multiple segments, each having a maximum of 128 data and 128 check blocks.

After version 1255 of Freenet, now cross-segment FEC is used, aimed to remove problem of big files stalling on 99.9% waiting for last 1 or few segments. This important change should dramatically improve lifetime of keys, fixing a problem that was affecting mostly big files (over around 80MB).