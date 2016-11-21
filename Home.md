Introduction
============

SqliteMagic is a SQLite database layer for Android that greatly reduces the amount of code needed to do database operations. It uses compile time annotation processing to generate the most efficient code tailored just for your app and unlike other similar libraries it uses  **no reflection** whatsoever. Generated code looks like handwritten which makes debugging very convenient.

Key Features
--------------

* Fluent and intuitive API that follows clean code guidelines
* Has its own [DSL](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building) (or Domain Specific Language) that emulates SQL in Java (inspired by [JOOQ](http://www.jooq.org/)).
* Minimal [setup](https://github.com/SiimKinks/sqlitemagic/wiki/Setup) needed
* Covers all [database operation](https://github.com/SiimKinks/sqlitemagic/wiki/Database-Operations) needs (for unsupported operations library also has [raw query](https://github.com/SiimKinks/sqlitemagic/wiki/Raw-Query) support)
* Full complex column support - [save complex data structures](https://github.com/SiimKinks/sqlitemagic/wiki/User-Defined-Objects-as-Columns) in one operation and query whole data structure in [one query](https://github.com/SiimKinks/sqlitemagic/wiki/Automatic-SQL-Perfecting) (SqliteMagic is able to parse all related objects from single result which enables huge performance gains)
* Support for [SQLite views](https://github.com/SiimKinks/sqlitemagic/wiki/Views)
* Persist any third party object with fully customizable [object transformers](https://github.com/SiimKinks/sqlitemagic/wiki/Object-Transformers)
* Support for [migrations](https://github.com/SiimKinks/sqlitemagic/wiki/Migrations)
* Unlike other similar libraries, it uses no reflection
* Built in [RxJava support](https://github.com/SiimKinks/sqlitemagic/wiki/RxJava-Support) with reactive stream semantics on queries and operations
* Built in [AutoValue](https://github.com/SiimKinks/sqlitemagic/wiki/Immutable-Objects) immutable objects support
* Implements multiple Android specific performance improvements that makes it probably the fastest library for Android SQLite database operations.

Getting Started
----------------

* [Setup](https://github.com/SiimKinks/sqlitemagic/wiki/Setup)
* [Defining Database Schema](https://github.com/SiimKinks/sqlitemagic/wiki/Defining-Database-Schema)
* [Database Operations](https://github.com/SiimKinks/sqlitemagic/wiki/Database-Operations)
* [Querying Objects](https://github.com/SiimKinks/sqlitemagic/wiki/Querying-Objects)
* [SQL Building](https://github.com/SiimKinks/sqlitemagic/wiki/SQL-Building)
* [RxJava Support](https://github.com/SiimKinks/sqlitemagic/wiki/RxJava-Support)
* [Migrations](https://github.com/SiimKinks/sqlitemagic/wiki/Migrations)

Support
--------

For bugs, questions and discussions please use the [Github Issues](https://github.com/SiimKinks/sqlitemagic/issues)