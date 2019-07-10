`--skip-storage-server-port-check` do not test storage server port at all

`--ignore-storage-server-port-check` do not abort if port is found to be closed (mainly for CI)

| interactive flag | launcher in memory | suite status | what happens |
| ---------------- | ------------------ | ------------ | ------------ |
| true             | no                 | running      | try to start it up but exit because ports will be inuse |
| true             | no                 | not running  | start up |