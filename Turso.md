## Turso

- The first alpha of Turso: The next evolution of SQLite
  - https://turso.tech/blog/turso-the-next-evolution-of-sqlite
  - https://news.ycombinator.com/item?id=44443342
  - https://news.ycombinator.com/item?id=44433997
- Turso SQLite Offline Sync Public Beta
  - https://turso.tech/blog/turso-offline-sync-public-beta
  - https://news.ycombinator.com/item?id=43535943
- Turso: Do It Yourself Database CDN with Embedded Replicas
  - https://turso.tech/blog/do-it-yourself-database-cdn-with-embedded-replicas
  - https://news.ycombinator.com/item?id=43024866

## Turso is rewriting SQLite in Rust

Turso is rewriting SQLite in Rust, and using simulator to find corruption bugs like TigerBeetle.
If you find corruption bug in this Turso database, like described in this video,
Turso company will pay you $ 1000 per corruption bug.
They plan to later increase the amount to pay per corruption bug to 10 000, 100 000 etc, when possible.
They will also later add more categories of bugs that would be accepted for payments.

Turso:

- https://www.youtube.com/watch?v=010OKqc3ObM&t=1s
- https://github.com/tursodatabase/turso
- https://turso.tech

TigerBeetle:

- https://www.youtube.com/watch?v=sC1B3d9C_sI&t=1s
- https://github.com/tigerbeetle/tigerbeetle
- https://tigerbeetle.com

From xet7 at https://lunduke.locals.com/post/7179575/sqlite-rust-rewrite-possibleforyoutogetmoney-turso-is-rewriting-sqlite-in-rust-and-using-sim?aid=10874538

Turso first forked SQLite, to have more fixes and features they needed, and to accept contributions:

https://github.com/tursodatabase/libsql

But, that SQLite C89 is very complex code, it's hard to contribute to.
They got to limits to what can be added to C89 version.

Turso originally had Rust version at separate GitHub account,
to see could someone contribute to it. After getting 30 contributors,
it was validated that there was a need for Rust version,
so they moved Rust version to turso github org.

The difference in Rust version is that:

There now is simulator, to check and verify for corruption bugs, like TigerBeetle.
So when SQLite C89 version corrupts data, Turso Rust version does not corrupt data.
With any database, biggest danger is if database gets corrupted.
Turso Rust version is also fixing concurrency, so that there can be a lot of writes at once.
All of this is very much needed.

TigerBeetle is done with Zig. Turso is made with Rust.

For me, this is not about what is the programming language.
This is about version of SQLite that does not corrupt data,
can handle high amount of concurrent writes, etc. I will use it in WeKan.
