# A tool for summarizing pipeline sucess and failures

The _last-pipeline-log-summary_ is distributed by _last-tool_. This bash function read the latest log files and summarizes the image reduction pipeline success and failures.

For example:

```
last-asocs --cmd "last-pipeline-log-summary s"
```

You can also use the l option to see the list of success and failed visits:
```
last-pipeline-log-summary l
```

You can also inspect specific night:
```
last-pipeline-log-summary s 20250428
```
