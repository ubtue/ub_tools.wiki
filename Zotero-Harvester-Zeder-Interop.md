Zeder is considered to be the primary source of metadata on the journals themselves. This database is maintained by
librarians and is, for all intents and purposes, a read-only source. The harvester config file is primarily generated
automatically from Zeder using the `zeder_to_zotero_importer` tool. The tool can also be used to update existing entries
in the config file with new data from Zeder.

## Importer
When importing a new entry from Zeder, the `zeder_to_zotero_importer` tool attempts to generate a config with the following fields:

| Fields                   |
|--------------------------
| Zeder ID                 |
| Zeder Modified Timestamp |
| Group                    |
| Entry Point URL          |
| Harvester Operation      |
| Upload Operation         |
| Online PPN               |
| Print PPN                |
| Online ISSN              |
| Print ISSN               |
| Update Window            |
| Expected Languages       |
| SSGN                     |


## Zeder Column Mapping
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
* [cpp/zeder_to_zotero_importer.cc](https://github.com/ubtue/ub_tools/blob/master/cpp/zeder_to_zotero_importer.cc)
* [cpp/lib/include/ZoteroHarvesterZederInterop.h](https://github.com/ubtue/ub_tools/blob/master/cpp/lib/include/ZoteroHarvesterZederInterop.h)
* [cpp/lib/src/ZoteroHarvesterZederInterop.cc](https://github.com/ubtue/ub_tools/blob/master/cpp/lib/src/ZoteroHarvesterZederInterop.cc)