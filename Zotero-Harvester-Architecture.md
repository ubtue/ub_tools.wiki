# Architecture
![Zotero Harvester Flowchart](https://user-images.githubusercontent.com/214450/74034140-fa92f800-49b7-11ea-94e9-50b1e2af3ab7.png)

The Zotero Harvester architecture is broadly divided into four modules/components:
* Config - This module handles all the configuration-related processes used by the harvester. It can be thought of an in-memory
  wrapper of the `zotero_harvester.conf` config file. It additionally contains classes to handle external data, i.e., zotero-enhancement-maps.
* Download - This module handles the fetching of metadata from remote servers. It contains logic for parallel processing
  of download requests, rate-limiting and communication with the Zotero translation server.
* Conversion - This module is responsible for converting the metadata extracted by the Zotero translation server into valid
  MARC-21 records. During the conversion process, additional filtering and augmentation of the metadata are performed.
* Util - This module contains the basic building blocks of logic that are used to build the aforementioned modules.


## Modules
### Config
The primary classes in this module are `GlobalParams`, `GroupParams`, `JournalParams`, and `EnhancementMaps`. The former three
classes map directly to different sections in the `zotero_harvester.conf` file: `GlobalParams` maps the entries in the unnamed/global
section of the config file, `GroupParams` corresponds to a named sections that qualifies as a "group", and `JournalParams` corresponds to
all other named sections that aren't "groups". The member variables of these classes correspond directly to individual INI entries in
their respective sections. An exhaustive documentation of the INI keys can be found in the `zotero_harvester.conf` file itself.

`EnhancementMaps` is a container class that wraps around mapping tables that map ISSN numbers to arbitrary values. These tables are a
part of the _zotero-enhancement-maps_ repository. Currently, only a single mapping table, viz., one mapping ISSN numbers to license
indicators, is supported. In the future, this class will be deprecated and removed entirely once the license indicators are stored directly
in the config file.

These classes are meant to be read-only, i.e., they are instantiated once at start-up when the config file and the enhancement maps are read-in. This is an **important invariant** as they are immutably shared between threads.

### Download
The Zotero harverster supports three different types of downloads when it comes to fetching metadata from websites: Direct, RSS, and Crawl.
* Direct - Divided into two modes: Translation Server, and Direct Query. The former sends a remote URL to the Zotero translation
  server and expects a JSON-response from the translation server that pertains to its metadata. The latter attempts to directly download
  the resource pointed to by the remote URL.

  Direct downloading (referring to the encapsulating download process, not the _Direct Query_ mode) is the fundamental building-block of the
  download module. In fact, the remaining two download types are built as abstractions on top of this method. While exposed to the API, this download process is only meant to be used internally, i.e., journals are **restricted** to RSS and Crawl. Results of direct downloads
  are cached on successful execution for the rest of the session.
* RSS - This is the primary download process used by journals. The resource pointed to by the remote URL is interpreted as a RSS feed.
  Individual items in the feed are then downloaded (using the Direct download process).
* Crawl - This is the secondary download process used by journals that have no RSS feed. The web page pointed to by the remote URL is
  downloaded and outgoing URLs satisfying a particular criterion are recursively crawled until a certain depth is reached. A second
  criterion is used to determine which URLs are meant to be harvested for their metadata.

The primary class in this module is `DownloadManager`. It is responsible for queuing and executing download operations. It is also responsible for rate-limiting downloads. This is done to prevent remote hosts from identifying the harvester as a(n unwanted) web-scraper.

Rate limiting is implemented at a domain-level. Every
queued download operation is separated into individual queues based on the domain of their remote URL. Each
domain queue has an associated `DelayParams` parameter that describes the timing information required to perform
the rate-limiting. `DelayParams` are initialized with the default delay parameters found in the _robots.txt_ file of each domain. If a domain does not provide the necessary parameters in its _robots.txt_ file, the final
delay parameters are calculated from the settings found in the harvester config file.

`DownloadManager` has a two-tiered queue system. Incoming download requests are added to a tier-1 queue that
corresponds to the request's download operation. Tier-1 queues act as a staging area for the tier-2 queues;
this minimizes contention in the highly multi-threaded harvesting scenario. A background worker thread
continuously polls the tier-1 queues at regular intervals and moves its contents to the tier-2 queues. Tier-2
queues separated by domain and download operation, i.e., each domain gets its own queues (one for each download
operation). Tier-2 queues are exclusively accessible to the background worker thread.

After the tier-2 queues are updated, the rate-limiter determines if new download tasks can be queued. This
depends on two factors: the total number of active download tasks and if there are any download tasks
active for a given domain. The rate-limiter ensures that no more one active download task is executing for
any given domain at any point in time. If a domain has an active download task, the rate-limiter waits until
it has run to completion before starting the next task in the domain's queue. Similarly, if the total number of
active download tasks (across all domains) reaches a specific threshold, no new tasks are queued until some of
the former run to completion. The threading model used by `DownloadManager` has individual allocations for each
download operation, i.e., Direct download operations have their own "pool", RSS their own, etc.

Active download tasks run asynchronously. Upon completion, `DownloadManager` automatically cleans up any resources
they used.

### Conversion
Once the Zotero translation server extracts metadata from a website, it returns it as a JSON object (the result
of a download operation). This JSON object is preprocessed and converted into a `MetadataRecord` object that
represents a format-agnostic metadata record. The converted object is then validated and augmented with extra
information. During the validation stage, multiple checks are performed to determine if the metadata record should
be excluded from conversion. Records that pass the exclusion check are then converted into MARC-21 records.

The `ConversionManager` class works similarly to the `DownloadManager` class.

### Util
Refer to the source code for a detailed break-down of what each class in the module does.


## Zeder Interoperability
Zeder is considered to be the primary source of metadata on the journals themselves. This database is maintained by
librarians and is, for all intents and purposes, a read-only source. The harvester config file is primarily generated
automatically from Zeder using the `zeder_to_zotero_importer` tool. The tool can also be used to update existing entries
in the config file with new data from Zeder.

### Zeder Column Mapping
Generally speaking, fields in the harvester config file roughly correspond to specific columns on Zeder. The fields that have a one-to-one
correspondence to Zeder columns are listed below:

| Zeder Column | Harvester Config Field        |
|--------------|-------------------------------|
| tit          | Journal Section Name          |
| eppn         | Online PPN                    |
| pppn         | Print PPN                     |
| essn         | Online ISSN                   |
| issn         | Print ISSN                    |
| spr          | Expected Languages            |
| ber          | SSGN                          |
| Z            | Zeder ID                      |
| Mtime        | Zeder Last Modified Timestamp |

The following fields are resolved programmaticaly:
| Harvester Config Field | Zeder Column(s)                                          | Comment                                                                                   |
|------------------------|----------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Group                  |                             -                            | Resolved using the source Zeder instance                                                  |
| Entry Point URL        | rss > p_zot2 > url2 > url1<br>rss > url2 > p_zot2 > url1 | Field priority for Zeder instance IXTHEO<br>Field priority for Zeder instance KRIMDOK |
| Harvester Operation    | rss                                                      | If 'rss' is valid, set to 'RSS'<br>Else set to 'CRAWL'                                |
| Upload Operation       | prodf                                                    | If 'zotat', set to 'TEST'<br>If 'zota', set to 'LIVE'<br>Else set to 'NONE'               |
| Update Window          | freq                                                     | Converted to an admissible range in days for a given year                                 |

## Source Files
* cpp/zotero_harvester.cc
* cpp/zeder_to_zotero_importer.cc
* cpp/lib/include/ZoteroHarvesterConfig.h
* cpp/lib/include/ZoteroHarvesterConversion.h
* cpp/lib/include/ZoteroHarvesterDownload.h
* cpp/lib/include/ZoteroHarvesterUtil.h
* cpp/lib/include/ZoteroHarvesterZederInterop.h
* cpp/lib/src/ZoteroHarvesterConfig.cc
* cpp/lib/src/ZoteroHarvesterConversion.cc
* cpp/lib/src/ZoteroHarvesterDownload.cc
* cpp/lib/src/ZoteroHarvesterUtil.cc
* cpp/lib/src/ZoteroHarvesterZederInterop.cc
* [zotero_harvester.conf](https://github.com/ubtue/zotero-enhancement-maps/blob/master/zotero_harvester.conf)