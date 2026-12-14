***************************************
* HGNC genenamesorg archived datasets *
***************************************
----------------------------------------------------------------------------
All data within this FTP server is freely available without any restrictions
----------------------------------------------------------------------------

Within this area of the FTP site we provide and archive of past complete HGNC
datasets and withdrawn files.

archive/
├── monthly/
│   ├── json/
│   │   ├── hgnc_complete_set_2020-07-01.json
│   │   ├── hgnc_complete_set_2020-08-01.json
│   │   ├── hgnc_complete_set_2020-09-01.json
│   │   ├── hgnc_complete_set_2020-10-01.json
│   │   ├── hgnc_complete_set_2020-11-01.json
│   │   ├── hgnc_complete_set_2021-01-01.json
│   │   ├── hgnc_complete_set_2021-02-01.json
│   │   ├── hgnc_complete_set_2021-03-01.json
│   │   ├── hgnc_complete_set_2021-04-01.json
│   │   ├── hgnc_complete_set_2021-05-01.json
│   │   ├── hgnc_complete_set_2021-06-01.json
│   │   ├── withdrawn_2020-09-01.json
│   │   ├── withdrawn_2020-10-01.json
│   │   ├── withdrawn_2020-11-01.json
│   │   ├── withdrawn_2021-01-01.json
│   │   ├── withdrawn_2021-02-01.json
│   │   ├── withdrawn_2021-03-01.json
│   │   ├── withdrawn_2021-04-01.json
│   │   ├── withdrawn_2021-05-01.json
│   │   └── withdrawn_2021-06-01.json 
│   └── tsv/
│       ├── hgnc_complete_set_2020-07-01.txt
│       ├── hgnc_complete_set_2020-08-01.txt
│       ├── hgnc_complete_set_2020-09-01.txt
│       ├── hgnc_complete_set_2020-10-01.txt
│       ├── hgnc_complete_set_2020-11-01.txt
│       ├── hgnc_complete_set_2021-01-01.txt
│       ├── hgnc_complete_set_2021-02-01.txt
│       ├── hgnc_complete_set_2021-03-01.txt
│       ├── hgnc_complete_set_2021-04-01.txt
│       ├── hgnc_complete_set_2021-05-01.txt
│       ├── hgnc_complete_set_2021-06-01.txt
│       ├── withdrawn_2020-09-01.txt
│       ├── withdrawn_2020-10-01.txt
│       ├── withdrawn_2020-11-01.txt
│       ├── withdrawn_2021-01-01.txt
│       ├── withdrawn_2021-02-01.txt
│       ├── withdrawn_2021-03-01.txt
│       ├── withdrawn_2021-04-01.txt
│       ├── withdrawn_2021-05-01.txt
│       └── withdrawn_2021-06-01.txt
└── quarterly/
    ├── json/
    │   ├── hgnc_complete_set_2020-07-01.json
    │   ├── hgnc_complete_set_2020-10-01.json
    │   ├── hgnc_complete_set_2021-01-01.json
    │   ├── hgnc_complete_set_2021-04-01.json
    │   ├── withdrawn_2020-10-01.json
    │   ├── withdrawn_2021-01-01.json
    │   └── withdrawn_2021-04-01.json
    └── tsv/
        ├── hgnc_complete_set_2020-07-01.txt
        ├── hgnc_complete_set_2020-10-01.txt
        ├── hgnc_complete_set_2021-01-01.txt
        ├── hgnc_complete_set_2021-04-01.txt
        ├── withdrawn_2020-10-01.txt
        ├── withdrawn_2021-01-01.txt
        └── withdrawn_2021-04-01.txt
Fig 1. A snapshot of the directory structure from 2021-06-07.

The root directory for the archive contains two directories, monthly and
quarterly and both contain two more directories for the file format of json and
tsv where json refers to the JavaScript Object Notation format and tsv refers to
text files that are separated using a tab (Tab Separated Variables). Under the
file format named directories you will then find the archived files in the file
format you have chosen (see Fig 1).

The monthly files are produced once a month (first update of the month) while
the quarterly files are produced on Jan, Apr, Jul & Oct using that month's
monthly archive file. If a monthly file is over 365 days old, the file will be
deleted for us to save disk space however, the quarterly files are not delete
currently so for snapshots older than 365 days please use the quarterly files.



