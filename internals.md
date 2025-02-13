# CaptainCredz internals

How does CaptainCredz (the core) works ?

Basically, the `Engine` is the conductor. It starts off by initializing a `Cache`, which relies on the cache database file to store every pair of credentials that was tried, along with metadata. It then instantiates the `Pool`, another core component of CaptainCredz.

The pool is in charge of yielding the credentials that need to be tried, with proper timing. To ensure timings, it starts a bunch of threads, which sleep and then perform a simple action (release a lock for the requests/batch delays, mark a user as ready for the user delay). The `get_creds()` method of the pool is thus blocking, waiting for the requests lock to be released by the previous try.

Plugins are instantiated by Workers, themselves instantiated by the Engine. When a pair of credentials is yielded by the Pool, it is put in the queue of the corresponding Worker by the Engine. The Worker waits on this queue, and calls the corresponding plugin's `test_authenticate` method on the credentials. The Worker then calls the engine's callback method with the plugin's result. This callback propagates the information to the Cache, the Pool, and triggers eventual post-action.