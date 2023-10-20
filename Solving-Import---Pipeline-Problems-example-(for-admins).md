Sometimes there are problems within the pipeline or import that admins should be able to fix. The easiest case are FTP-related problems, e.g. connection problems or problems with incomplete exports on the BSZ side. In this case you might get an error mail, e.g. like this:

```
03:00 fetch_marc_updates.py: Script error (script: fetch_marc_updates.py)! (from: sobek.ub.uni-tuebingen.de)
bsz_util.py.DownloadRemoteFiles: Skip downloading since apparently generation of the files on the FTP server is not complete!
```
In this case, you should check if the generation of the file on the FTP server has finished (if not, maybe we have to contact the BSZ in this case). To check this, you need the FTP access credentials if you don't have them. check the script:

```
vim /usr/local/ub_tools/cronjobs/fetch_marc_updates.py
```
In this case, you will find a comment there:

```
#!/bin/python3
# -*- coding: utf-8 -*-
#
# A tool for the automation of tarball downloads from the BSZ.
# Config files for this tool look like this:
# (in addition, see BSZ.conf and smtp_server.conf)
```

All our conf files are in `/usr/local/var/lib/tuelib`. If you search for the related conf there, you will find the credentials in `cronjobs/BSZ.conf`.

(You can use any FTP program like FileZilla or also the ftp program to check).

Depending on the system type, you have to navigate either to the `ixtheo` or `krimdok` folder. In this example related to KrimDok you can see that the latest file has finished being written around 3:54.

![grafik](https://github.com/ubtue/ub_tools/assets/26873381/989d872e-6be4-4ab5-95a9-3b7b8e0df10c)

If you go to the corresponding server (in this case sobek) and use crontab -l, you can see when the scripts are scheduled:
![grafik](https://github.com/ubtue/ub_tools/assets/26873381/0e7a7223-68cb-4587-8501-cce56d401e57)

In the screenshot you can see the following line:
`0 3 * * * cd "$BSZ_DATEN" && "$BIN/fetch_marc_updates.py" "$EMAIL" > "$LOG_DIR/fetch_marc_updates.log" 2>&1`

**So this means that the script started at 3:00 which matches the information from the email. Since the latest file has been finished at 3:54, it simply means that the data is ready now and we have to re-run all processes.**

The following processes are the most important processes in the pipeline and belong together:

- `fetch_marc_updates`: This downloads the new differential data from the FTP server
- `merge_differential_and_full_marc_updates`: This merges the differential data together with the existing data on our server from the previous run.
- `create_refterm_file`: This analyses the complete merged data and generates temporary files we need for running the pipeline.
- `initiate_marc_pipeline`: This starts the major process of augmenting the marc data as well as importing all data into the Solr index (can run multiple hours).

Since the error has occurred in the 1st of the 4 scripts, you have to re-run all of them.