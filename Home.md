* put readme snippets in config for things that derive from `mk` (actually maybe we should put that in `mk` itself...)
* does `mk` benefit at all from `datazen`?
* every phony and every function should be documented, so we should do some templating maybe

Also, how do we enforce 100% code coverage?

We also need to make `venv` creation more sophisticated so that we don't install pointless stuff into "non dev" `venv`s.