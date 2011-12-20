## Changes introduced with Pyinotify 0.9.3

* Added support for new command line option `--comand` to run a shell command on each event.
* Notable bugfixes [[IN_Q_OVERFLOW handling|https://github.com/seb-m/pyinotify/commit/43f47fed3a28b7cd62cfcf1bcfa948d7499a0407]] and [[logger support|https://github.com/seb-m/pyinotify/commit/6bee47701efa5613605988af10593a3c69682ba3]].

## Changes introduced with Pyinotify 0.9.2

* Added support for systems without ctypes / libc / libc+inotiy. This works by compiling a C file accessing inotify's syscalls (like in pyinotify 0.7.1). However it should be noted, this file is not compiled unless necessary, `setup.py` try to detect if it needs it or not. As before, in the most common case where `ctypes` are used to access inotify, `pyinotify.py` still can be used as a standalone file. For more details see [[this commit|https://github.com/seb-m/pyinotify/commit/fec920a2146f78802f1a28a7f4c47f5c97426a7e]]. Notice, currently inotify's system wide variables `max_user_instances` , `max_user_watches`, `max_queued_events` can only be accessed when ctypes are used otherwise there are set to `None`.
* Replaced exception `UnsupportedLibcVersionError` by `InotifyBindingNotFoundError`. `WatchManager.__init__()` may raise this exception on error.
* Improved the mitigation of [[this issue|https://github.com/seb-m/pyinotify/issues/2]].


## Changes introduced with Pyinotify 0.9.1

* Added new command line options `--version`, `--raw-format` (to disable colorized output).
* Added new method `WatchManager.close()` to explicitly close inotify's file descriptor (and delete all watches), see [[commit|http://github.com/seb-m/pyinotify/commit/80e1afc95893350e6e59230993e26376e279327c]].
* Removed optional argument `force_kill` for notifier's daemonization, it could be abused, also support new argument `pid_file=False` to not write the pid into a file, see [[commit1|http://github.com/seb-m/pyinotify/commit/155e2f5d0dfeff210198856b2b03d53d8e810c52]] and [[commit2|http://github.com/seb-m/pyinotify/commit/909f985842fcae8a45d9591017112186e68a723d]].

## Changes introduced with Pyinotify 0.9.0

* It is possible to stop `Notifier` instance from its associated event loop's callback function, see [[this commit|http://github.com/seb-m/pyinotify/commit/a3fbdda201166260886f2644f4fe725e5a832fd5]].
* It is safe now to call `add_watch()` multiple times on the same path without any risk of modifying existing watches, see [[this commit|http://github.com/seb-m/pyinotify/commit/f7510650b8e9950247d14841967eb64d0b2d0294]].
* Similar events can be coalesced together, see [[this commit|http://github.com/seb-m/pyinotify/commit/134f1628ed438995b0367c76ea749d9d11067eb6]].

## Changes introduced with Pyinotify 0.8.9

* The syntax of exclusion filter files has changed see the [[related commit|http://github.com/seb-m/pyinotify/commit/7bbd6dab1c317314161567a6088076282100f736]] and the new syntax [[exclude.lst|http://github.com/seb-m/pyinotify/tree/master/python2/examples/exclude.lst]]. This new way of parsing external patterns is safer.
* Pyinotify is not licensed anymore under GPL2+, its new license is now the [[MIT License|http://www.opensource.org/licenses/mit-license.php]].
* This is the first release to support Python 3.


## Changes introduced with Pyinotify 0.8.7

A new function was added in order to provide a minimal compatibility mode with Pyinotify 0.7.1. Call this function from your code only if it was developed for the old versions of Pyinotify (<= 0.7.1) (although you should strongly consider upgrading your code, read [[this link|http://github.com/seb-m/pyinotify/blob/master/NEWS_old]] for more details on what has changed). The compatibility mode is set to `False` by default therefore you have to make an explicit call to activate it (note that once this mode is activated at runtime, it is not possible to disable it).

```python
import pyinotify
#  [... old code ...]
if __name__ == '__main__':
    pyinotify.compatibily_mode()  # Turns on compatibility mode
    #  [... old code ...]
```

## Changes introduced with Pyinotify 0.8.0

### Structural modifications

* pyinotify.py is now a standalone file.
* The namespace is reduced to `pyinotify`. Thus, you access everything from `pyinotify`, For instance accessing `max_user_instances` attribute :
```sh
>>> import pyinotify
>>> pyinotify.max_user_watches
<max_user_watches=524288>
>>> pyinotify.max_user_watches.value
524288
>>> pyinotify.max_user_watches.value = 42
>>> pyinotify.max_user_watches.value
42
```
* Likewise, events names are directly accessible at pyinotify's scope eg: `pyinotify.IN_MODIFY`.
* Event instances provide a new attribute: `an_event.pathname`. Example: `<Event dir=False mask=0x100 maskname=IN_CREATE name=foo path=/tmp pathname=/tmp/foo wd=1>`


### Chaining several processing functions together

* ProcessEvent instances can be chained together, see [[chain.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/chain.py]].


### Debugging and statistics

* The [[logging module|http://docs.python.org/library/logging.html]] is used for debugging and logging errors, it can be accessed through `pyinotify.log` and its level set with `log.setLevel(level)` (by default the level is set to 20 when pyinotify is imported and is set to 10 when it is executed from command line
```python
import pyinotify
# [...]
# Modify logging level
pyinotify.log.setLevel(10)
# output debug message
pyinotify.log.debug('debug msg2')
```
* There is a tiny functionality available to display statistics see new option `-s` (from command line) and this example [[stats.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/stats.py]], which has given this output



### New method `Notifier.loop()`

* `Notifier` now provides a `loop()` method (the former pattern `while True: ...` is now useless), see [[loop.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/loop.py]].


### Policy for reading events

* `select.poll` timeout's value is set to `None` when called from `Notifier` and `ThreadedNotifier`.
* `Notifier's` constructor accepts `read_freq`, `threshold` and `timeout` as parameters, for specifying at which frequency and when to read new events. `read_freq` sets the minimal period of time between two read of events (0s by default), sleeping during the rest of time. `threshold` is the minimal size (0 byte by default) of accumulated events needed before processing the queue (must be used in combination with `read_freq`, read the docstrings for more details). `timeout` is the parameter given to `select.poll`.
```python
# examples:
n = Notifier(wm, read_freq=0, threshold=0, timeout=None)  # values by default read events asap
n = Notifier(wm, read_freq=5)  # read events every 5s
n = Notifier(wm, read_freq=5, threshold=512)  # read events every 5s if size to read is >= 512 bytes
```


### Functionality for helping watch transient files

* Supports simplified watch of transient files (for instance for watching pid files `/var/run/myapp.pid`), see [[transient_file.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/transient_file.py]], [[transient_file.sh|http://github.com/seb-m/pyinotify/tree/master/python2/examples/transient_file.sh]].


### Daemonize pyinotify

* Ability to detach and daemonize Notifier instances, see [[daemon.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/daemon.py]]
```python
notifier.loop(daemonize=True)  # By default writes its pid to /var/run/<scriptname>.pid
```


### Exclude files from being watched

* `WatchManager` and `.add_watch` support an exclusion path filter: a boolean function can optionally be called each time a new path is about to be watched, if this predicate returns `True` this path is excluded (i.e. not watched). 
* See how it works through this example [[exclude.lst|http://github.com/seb-m/pyinotify/tree/master/python2/examples/exclude.lst]] and [[exclude.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/exclude.py]].


### Various improvements

* There is a way to delegate initialization to `my_init(*kargs)` when `ProcessEvent's` subclass is instantiated. Override this method in your subclass for achieving custom initialization. Moreover, you must instantiate your class with keyworded arguments, see the following example [[chain.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/chain.py]].
```python
class Log(ProcessEvent):
    def my_init(self, pathname):
        self._fileobj = file(pathname, 'w')
# [...]
notifier = Notifier(wm, Empty(TrackMofications(Log(pathname=f)), msg='outer'))
```
* Accepts a New option `-e` list,of,events,separated,with,commas. It works like this `python pyinotify.py -e IN_CREATE,IN_DELETE`

