# Yalc Config Documentation
All parameters of the Yalc configuration file are described on this page.

## Config file
Yalc follows the convention over configuration approach, so the path
for the configuration file is always static and can not be changed
at the moment. General properties of the config file:

* The config file location is always: `/etc/yalc.toml`
* The format of the config is always: `toml`
* The config file does not contain any optional parameters

## Example config
You can also create this example config file via `yalc config init`:
```toml
# Yalc log rotation config
dry_run = false
mode = "FileSize"

keep_rotate = 3

missing_files_ok = true
copy_truncate = true

file_list = [
    "/var/log/test.log",
    "/opt/app/logs/server.log"
]

[retention]
file_size_mib = 10
last_write_h = 5
```

## Config parameters
| Parameter                | Type                                | Description                                                                                                                                                                                                                  |
|--------------------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dry_run                  | bool                                | If set to true, operations are logged but not executed.                                                                                                                                                                      |
| mode                     | enum (FileSize, LastWrite, All)     | Determines the condition for cleanup. `FileSize` checks if the file size exceeds `retention.file_size_mib`. `LastWrite` checks if the last write operation is older than `retention.last_write_h`. `All` evaluates both. |
| keep_rotate              | u64                                 | The number of files to keep during file rotation. The oldest file is deleted if this number is exceeded.                                                                                                                     |
| missing_files_ok         | bool                                | If set to true, no error is printed if a file in the file list doesn't exist.                                                                                                                                                |
| copy_truncate            | bool                                | If set to true, Yalc copies the file and empties it without disturbing the process still writing to it.                                                                                                                      |
| file_list                | Vec<String>                         | A list of all file paths to be processed.                                                                                                                                                                                     |
| retention.file_size_mib  | u64                                 | The size in MiB (1024 * 1024 bytes) that a file must exceed to be cleaned up.                                                                                                                                                 |
| retention.last_write_h   | u64                                 | The number of hours since the last write operation before a file is cleaned up.                                                                                                                                               |