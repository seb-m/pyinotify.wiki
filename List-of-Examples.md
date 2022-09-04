## Short Examples

* [[loop.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/loop.py]]: minimal example, should be read first
* [[daemon.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/daemon.py]]: simple example demonstrating how to daemonize pyinotify
* [[chain.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/chain.py]] shows how to chain together several processing methods for the same event
* [[exclude.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/exclude.py]] and [[exclude.lst|http://github.com/seb-m/pyinotify/tree/master/python2/examples/exclude.lst]] show how to exclude a list of files from being watched
* [[not_quiet.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/not_quiet.py]] demonstrates how to raise exceptions on errors
* [[stats.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/stats.py]]: simple example for displaying statistics, but it is a pretext for using processing methods, as well as chaining and callback functions on `notifier.loop()`
* [[stats_threaded.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/stats_threaded.py]] has the same purpose than `stats.py` but use a separate thread instead, this demonstrate how to use `ThreadedNotifier`
* [[transient_file.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/transient_file.py]] and [[transient_file.sh|http://github.com/seb-m/pyinotify/tree/master/python2/examples/transient_file.sh]] is used for watching a transient file
* [[tutorial_asyncnotifier.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/tutorial_asyncnotifier.py]]: simple example using `AsyncNotifier` class as notifier (relies on [[asyncore|http://docs.python.org/library/asyncore.html]] module)
* [[tutorial_notifier.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/tutorial_notifier.py]] and [[tutorial_threadednotifier.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/tutorial_threadednotifier.py]] are used as examples in the [[Tutorial]]
* [[autocompile.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/autocompile.py]] can be used to recompile a target automatically when monitored files are modified.
* [[coalesce.py|http://github.com/seb-m/pyinotify/tree/master/python2/examples/coalesce.py]]: coalescing events.


Directly browse all these [[examples files|http://github.com/seb-m/pyinotify/tree/master/python2/examples]] from Pyinotify's repository.

## Third parties examples / projects

* [[react|https://github.com/copton/react]], Alexander Bernauer's command line tool for inotify. Used for example to trigger execution of test suites when source files change.
* [[spotter|http://github.com/borntyping/spotter]], another command line tool for running arbitrary commands when files change.
* [[doit|http://pydoit.org]], a build-tool with built-in support for Pyinotify.
* [[pyinotifyd|https://github.com/spacefreak86/pyinotifyd]], A daemon for monitoring filesystem events with inotify on Linux and execute tasks (Python methods or Shell commands) with an optional delay.
* [[watchit|https://github.com/ichthyosaurus/watchit]], a command line tool for waiting for files to get modified, with optional support for basic polling.

If you wrote a short, self-contained example / project using Pyinotify and you want to share it, please edit this section or drop me a mail and I will include it here.
