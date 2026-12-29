---
layout: post
date: "2026-12-28"
lastchange: "v050 update @kiwix.md"
url: "https://bomonike.github.io/kiwix"
file: "kiwix"
title: "Kiwix"
excerpt: "Read Wikipedia and other knowledge offline in the Kiwix app."
tags: [ai, benchmarks]
comments: true
created: "2024-12-28"
mathjax: true
---
<i>{{ page.excerpt }}</i>
{% include l18n.html %}
{% include _toc.html %}

The Kiwix Swiss non-profit maintains an online website, and <a target="_blank" href="https://get.kiwix.org/en/solutions/applications/kiwix-reader/">mobile app</a> to read their massive repository of Wikipedia and other knowledge sources.

At time of this writing, I exported 1,333 .zim files stored in 1867 files from:

    * https://get.kiwix.org/en/solutions/catalog/
    * https://get.kiwix.org/en/solutions/applications/download-options/
    <br /><br />

1. Use Claude to extract into aria2-input.txt at $HOME/Projects/mycloud 
1. Get a USB drive at least 4 TB to be /Volume/whatever and mount in via a USB-C cable
1. <tt>yes | brew install aria2</tt>  # utility to read aria2-input.txt
1. Run to download .zim compressed files using aria2 into /Volume/whatever/kiwix
   ```
   MY_USB="wdc6tb"
   cd "/Volume/$MY_USB/kiwix"
   aria2c -i kiwix/aria2-input.txt -j 4 -c
   ```
1. After interruption, rerun aria2c command above.
1. Install Kiwix app to read 

<pre>
cd /Users/johndoe/Projects/mycloud 
aria2c -i kiwix/aria2-input.txt -j 4 -c
</pre>


## .zim compression

Kiwix 
https://en.wikipedia.org/wiki/ZIM_(file_format)

Over time, the ZIM has used gzip, bzip2 and since almost 10 years the lzma2 version of the xz library.

.zim uses Zstandard (zstd) is a newer compression format than .gzip (DEFLATE).

Zstandard is faster to decompress.

ZIM adds extras, like indexes for search and fast random access. These take up some space, so the size gap may be smaller than the algorithms alone suggest.

Zstandard gives a ratio similar to LZMA, which is generally stronger than gzip. 

https://github.com/openzim/libzim/issues/84

But remember text shrinks a lot, and images and video barely shrink at all.

A ZIM file can't be openned like a gzip archive. 
A reader such as like Kiwix and Wikipedia is needed to open a zim file.

https://wiki.openzim.org/wiki/Build_your_ZIM_file
Zimit turns almost any website into a ZIM. You can request one through the hosted site zimit.kiwix.org, or run it yourself in.
https://github.com/openzim/zimit
It crawls the site with Browsertrix Crawler, then converts the result with warc2zim.
https://wiki.openzim.org/wiki/ZIM_File_Format
ZIM groups many entries into one compressed cluster, which makes compression much more efficient.

openZIM's zimscraperlib is a Python library for building ZIM scrapers.

Content-specific scrapers:
* MWoffliner handles Wikipedia, Wiktionary, and other MediaWiki sites. It runs through npm or Docker.
* Sotoki handles Stack Exchange sites like Stack Overflow.
* Nautilus handles a folder of documents.
* zimwriterfs for a folder of HTML you already have

https://farm.openzim.org/support-us
Zimfarm is Kiwix's platform for automating the creation and updating of ZIM files.



## kiwix-runner.sh

bash script to setup on a mac a locally-run supervisory agent that runs continuously invokes, monitors, and measure several bash shell scripts. Add size-based log and metrics.jsonl rotation to the macOS script supervisor setup.

Add size-based log and metrics.jsonl rotation to the macOS script supervisor setup.
Support parallel script execution and lockfiles.
Include launchd.out.log and launchd.err.log in rotation.

 run-manifest.sh which issues log entrie
run-manifest.sh processes one line at a time from file ~/projects/mycloud/kiwix/manifest.tsv which has 1333 lines.
Its processing is deliberately slow to not overwhelm the server.

The supervisory agent opens another tab to monitor the logs being created in the first tab.
That's in order to calculate the rate of progress, estimate percentage progress and 
calculate time of completion toward all lines in the entire manifest.tsv file.


## Bash techniques

supervisor.sh (Concurrent + Lockfiles + Rotation)

Restart with ~/.local/bin/script-ctl restart,

watch ~/.local/share/script-supervisor/logs/supervisor.log for any skipped (already running; lock held) entries.

