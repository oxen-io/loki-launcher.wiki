`--start-only` - don't enter interactive console mode, just try to start suite if not already started.
`--connect-only` - don't start any daemons if not running, just try to get an interactive terminal



| command line options | interactive flag | launcher in memory | suite status | what happens |
| -------------------- | ---------------- | ------------------ | ------------ | ------------ |
| start-only           | true             | no                 | running      | try to start it up but exit |
| start-only           | true             | no                 | not running  | start up |