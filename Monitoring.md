## Monitoring
Monitoring is a huge and complex works for us, in different level, we need totally different reporting with specific dimensions. _Skull_ natively support few methods for the monitoring:
* Logs
* Counters
* Runtime Status

### Monitor Logs
This is the original way for almost all the program, user can check the `$run/log/skull.log`, and do whatever they want for the analysis/monitoring.

### Monitor Counters
By default _Skull_ program will bind port `7759` in _localhost_, user can fetch the counters which they defined and push them to some reporting dashboards/systems. Simply run `telnet localhost 7759`, then type `metrics` or `last`.

```console
final@ubuntu: ~>telnet 0 7759
Trying 0.0.0.0...
Connected to 0.
Escape character is '^]'.
Trying 0.0.0.0...
Connected to 0.
Escape character is '^]'.
help
commands:
 - help
 - metrics
 - last
 - status|info
metrics
2015:12:26_01:36:54 to 2015:12:26_01:37:33
skull.core.g.global.timer_complete: 39.000000
skull.core.g.global.connection_create: 1.000000
skull.core.g.global.response: 1.000000
skull.core.g.global.entity_create: 43.000000
skull.core.g.global.uptime: 39.000000
skull.core.g.global.entity_destroy: 39.000000
skull.core.g.global.latency: 148.000000
skull.core.g.global.timer_emit: 41.000000
skull.core.g.global.request: 2.000000
skull.core.t.worker.master.timer_complete: 39.000000
skull.core.t.worker.master.entity_create: 43.000000
skull.core.t.worker.master.entity_destroy: 39.000000
skull.core.t.worker.master.timer_emit: 41.000000
skull.core.t.worker.worker-0.accept: 1.000000
skull.core.t.worker.worker-0.latency: 148.000000
skull.core.t.worker.worker-0.response: 1.000000
skull.core.t.worker.worker-0.request: 2.000000
```

### Monitor Runtime Status
This is another way to expose the _Skull-Engine_ status, these information are all the low-level status, user can use it to detect some system issues. Simply run `telnet localhost 7759`, then type `info`.

```console
final@ubuntu1404: ~/code/github/skull>telnet 0 7759
Trying 0.0.0.0...
Connected to 0.
Escape character is '^]'.
info
status: 2 (0: init 1: starting 2: running 3: stopping 4: destroying)
version: 0.9.6
git_sha1: 8fa693c35615567dec1c3b1ff7491083235377de
compiler: gcc 4.8.4
compiling_options: -O2
pid: 9319
max_open_files: 1024
config: /home/final/skull_tests/test/run/skull-config.yaml
worker_threads: 1
bio_threads: 1
log_file: skull.log
log_level: 1 (0: trace 1: debug 2: info 3: warn 4: error 5: fatal)
uptime(s): 5
working_dir: /home/final/skull_tests/test/run
workflows: 1
modules: 1
module_list: test call_times: total 0 | unpack 0 | run 0 | pack 0 ;
services: 0
service_list:
entities: total: 1 inactive: 0 entity_none: 0 entity_net: 1 entity_timer: 0 entity_ep: 0 entity_ep_timer: 0 entity_ep_txn_timer: 0
cpu_user: 0.05
cpu_sys: 0.07
cpu_user/sys: 0.68
memory_rss(bytes): 7384
swaps: 0
page_faults: 0
block_input: 0
block_output: 8
signals: 0
voluntary_context_switches: 14523
involuntary_context_switches: 48
```