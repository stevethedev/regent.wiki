Modern websites and applications almost always need some kind of database to
function. Regent recognizes this as a need, and so provides a set of integrated
database abstraction tools to make handling the database easier.

Regent aims to blend the opposing requirements of flexibility and power in one
set of libraries. The result is an implementation-neutral interface that has
the ability to build queries for users, but still offers the flexibility to
tune them on your own. In other words, Regent is as helpful as you want it
to be.

## Supported Technologies

Regent has official support for the following databases:

1. PostgreSQL 9.6 +
1. MariaDB 10.2 +

## Connection

Regent Connections are the lowest form of communication between Regent proper
and the underlying technologies. In the case of PostgreSQL, this means
[node-postgres]; and in the case of MySQL, this means [mysql].

## Query Builder

## Record

[mysql]: https://github.com/mysqljs/mysql
[node-postgres]: https://github.com/brianc/node-postgres
