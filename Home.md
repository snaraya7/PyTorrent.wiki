# PyTorrent schema

The downloaded data (For example PyTorrent_Both_Docstrings_UserComments.zip) will have the following folder structure:
```
PyTorrent_Both_Docstrings_UserComments
└───both
    ├───test (contains test_scenario_both_*.jsonl.gz files)
    ├───train (contains train_scenario_both_*.jsonl.gz files)
    └───valid (contains valid_scenario_both_*.jsonl.gz files)
```

Each *.gz file contains a *.jsonl file. Each *.jsonl file contains many json entries (each representing a <P, NL>)

```
Below is an example of an entry in a jsonl file (train_scenario_both_chk_0.jsonl)
```





