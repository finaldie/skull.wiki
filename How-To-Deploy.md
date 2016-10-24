## How To Deploy
Deployment is the next step after we passed the testing stage.

```console
final@ubuntu1404: ~/code/github/skull>skull help deploy
usage:
  skull deploy [absolute-path]
```

### Deploy to Local
_Deploy to local_ means deploy the running environment to the `run` folder in current project. It's easy for users to start a local manual testing. To deploy _Skull_ project, it's easy, just run:
```console
skull deploy
```

And in the running folder, it looks like this:
```console
final@ubuntu1404: ~/skull_tests/test/run>ls
bin/  ChangeLog.md  etc/  lib/ 	log/  README.md  skull-config.yaml
```

### Deploy to Specific Location
For production use case, users want to deploy it to a specific location, that's simple as well:
```console
skull deploy ./project
```

## Start Skull
After deployment, users can start the project by `skull start`, details:
```console
final@ubuntu1404: ~/code/github/skull>skull help start
usage:
  skull start [running_dir] [-D]
  skull start [running_dir] --memcheck
  skull start [running_dir] --gdb
  skull start [running_dir] --strace
  skull start [running_dir] --massif
```

A quick demo:<br>
[![skull demo 2](http://g.recordit.co/vSON9N6nuV.gif)]()