##1. increase process/memeotry
```
alter system set processes=2000 scope = spfile;
alter system set memory_max_target=5g scope=spfile;
alter system set memory_target=5g scope=spfile;
create pfile from spfile;
```