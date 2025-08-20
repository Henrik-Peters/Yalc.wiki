# Yalc - Best Practices
To effectively use Yalc for log file cleanup, consider these best practices when configuring yalc:

* **Start with** `dry_run`: Always begin by setting `dry_run` to `true`. This allows you to test your configuration and see exactly which files would be affected without actually modifying them. You can review the logged output to ensure your settings are correct before a live run.
* **Choose the right** `mode`: The `mode` parameter is key to defining your cleanup strategy.
  - Use `FileSize` for logs that grow rapidly but have a short lifespan.
  - Use `LastWrite` for archives or logs that are written infrequently and need to be cleaned up based on age.
  - Use `All` for a comprehensive approach, ensuring you catch all files that meet either a size or age threshold. This is a good general-purpose setting.
* **Tune** `keep_rotate`: The `keep_rotate` value should be set based on your storage capacity and retention needs. A higher number keeps more backups, which can be useful for debugging. A lower number saves disk space. Zero should only be used if it is acceptable that there may be no logs shortly after cleanup.
* **Use** `copy_truncate` **for active logs:** If you are cleaning up a log file that is currently being written to by an active process, always use `copy_truncate`. This prevents the process from being interrupted, ensuring your application continues to log without issues. However, some processes also notice when their log file has been deleted and then recreate it on their own.
* **Refine** `retention` **settings**: Adjust `retention.file_size_mib` and `retention.last_write_h` to match your system's specific needs.