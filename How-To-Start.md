## Install Skull
As mentioned in **Introduction**, skull includes 3 majors parts: _skull-core_, _skull-apis_ and _skull-scripts_. To play with it, install _Skull_ first, then use _skull_ commands to create/manage a skull project.

### Install Dependencies
The example environment is _Ubuntu14.04_.

```console
sudo apt-get install valgrind expect libyaml-dev python-dev python-pip libprotobuf-dev protobuf-compiler libprotobuf-c0-dev protobuf-c-compiler
sudo pip install PyYAML protobuf pympler WebOb

git clone git@github.com:finaldie/skull.git
cd skull
git submodule update --init --recursive
make dep
sudo make install-dep
```

### Build and Install
```console
make -j4
sudo make install
```

**Notes:**
 * If you do not want to enable `jemalloc`, use `make -j4 disable_jemalloc=true` to build it
 * For some _Linux_ Releases, you might need to use `CFLAGS`, `CXXFLAGS`, `LDFLAGS` to finish the build

After that, _Skull_ has installed into the system, and type `skull` you would see:
```console
final@ubuntu1404: ~>skull
Skull 0.9.6 - A fast to start, easy to maintain, high productivity serving framework.
More information see https://github.com/finaldie/skull

usage:
 \_ skull create
 \_ skull config
 \_ skull common
 \_ skull workflow
 \_ skull module
 \_ skull service
 \_ skull build
 \_ skull deploy
 \_ skull start
 \_ skull version
 \_ skull help
```

Now, _Skull_ is ready, read the following to create a project :)

## Basic flow
[![skull demo 1](http://g.recordit.co/6yGrVG7i0s.gif)]()

To create a basic skull project, it just needs few steps:
* `skull create project`
* `skull workflow --add`
* `skull module --add`
* `skull service --add` (optional)

## Play With It
After you created above, by default the skull project is a echo-back server, you can play with it by running:
* `skull build`
* `skull deploy`
* `skull start`

[![skull demo 2](http://g.recordit.co/vSON9N6nuV.gif)]()

## Configuration
When you created a skull project, the default project config is there: `$project/config/skull-config.yaml`, you would tune some flags if needed. (Run `skull config` will dump the config content as well)

```console
thread_num: 1
command_port: 7759
bio: 1
log_name: skull.log
log_level: debug

# Optional workflow item 'bind4': which IPv4 address we want to bind, by default is 127.0.0.1
workflows:

# Optional service item 'max_qsize': control the max_queue_size, by default is 1024
# Optional workflow item 'timeout': transcation timeout, unit is millisecond, by default is 0 (no timeout)
services:

languages: [cpp, py]

# Optional global item 'max_fds': means max open files, if there is no right
#  permission to set it successfully, the engine will use the default bash value
## max_fds: 65535
```

## Counter Definition File
After you created a project, the counter definition file is at `$project/config/metrics.yaml`:

```console
final@ubuntu1404: ~/skull_tests/test>cat config/metrics.yaml
module:
    type: static
    metrics:
        request:
            desc: module request counter
        response:
            desc: module response counter

# every transcation have its own metrics
transcation:
    type: dynamic
    metrics:
        request:
            desc: transcation request count
        response:
            desc: transcation response count
```

Add your own counters into this file, then every time you run `skull build` or `skull common --metrics-gen`, the corresponding counter source file will be generated.

## Module/Service Config Items
### Cpp Module Config
The Module Configuration file is at `src/modules/$ModuleName/config/config.yaml`:
```console
> cat config.yaml
test_item: 123
test_rate: 1.0
test_name: module
test_bool: true
```

So, user can define their own config items there, and every time when run `skull build` or `skull common --config-gen`, _Skull_ would convert this raw config file to a Cpp source file, then user can use it easier without do a manual conversion.

### Python Module Config
The Module configuration file is at `src/modules/$ModuleName/config.yaml`, and python module support full functionality of yaml parsing, which means user can define a complex config if needed. And every time when run `skull build` or `skull common --config-gen`, _Skull_ would convert this raw config file to a python yaml Object be passed to `module_init` entry.

### Cpp Service Config
The service configuration file is at `src/services/$ServiceName/config/config.yaml`, everything is the same as the Cpp Module configuration.

**Notes:** Currently _Skull_ do not support Python service due to performance issue.