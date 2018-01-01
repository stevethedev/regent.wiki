Modern websites and applications almost always need some kind of database to
function. Regent recognizes this as a need, and so provides a set of integrated
database abstraction tools to make handling the database easier.

## Getting Started

Regent aims to blend the opposing requirements of flexibility and power in one
set of libraries. The result is an implementation-neutral interface that has
the ability to build queries for users, but still offers the flexibility to
tune them on your own. In other words, Regent is as helpful as you want it
to be.

Currently, Regent officially supports the two databases:

1. PostgreSQL (9.6+)
1. MariaDB (10.2+)

**NOTE:** Regent *may* work on other technologies or versions, but has only been
tested on the above platforms.

## Configuration

Database connections are configured in the [System Configuration] when
instantiating Regent.

### Database Configuration

```javascript
module.exports.Database = {
    driver: 'PostgreSQL',
    enabled: true,
    options: {
        database: 'regent',
        password: 'regent',
        username: 'regent',
    },
}
```

### Default Configuration
#### Basic Configuration

Some configuration defaults apply to all databases:

```javascript
module.exports.Database.options = {
    // The name of the database to access
    database: null,

    // The host to connect to
    host: 'localhost',

    // The maximum number of clients to open
    maxClients: 10,

    // The password to authenticate to the database with
    password: null,

    // The port to connect with
    port: null,

    // The prefix to apply to all table names (if any)
    prefix: '',

    // The SSL configuration options
    ssl: false,

    // The number of milliseconds to wait before timing out (or 0 for no limit)
    timeoutConnection: 0,

    // The username to authenticate to the database with
    username: null,
}
```

#### MariaDB/MySQL Configuration

To activate the MariaDB/MySQL driver, set the [System Configuration]'s
`Database.driver = 'PostgreSQL'`. These are the default MariaDB/MySQL options:

```javascript
module.exports.Database.options = {
    // The character set (or collation) to use
    charset: 'utf8',

    // The port to connect with
    port: 3306,
}
```

#### PostgreSQL Configuration

To activate the PostgreSQL driver, set the [System Configuration]'s
`Database.driver = 'PostgreSQL'`. These are the default PostgreSQL options:

```javascript
module.exports.Database.options = {
    // The minimum number of connections to keep alive
    minClients: 0,

    // The port to connect with
    port: 5432,

    // How long to wait before an idle connection times out (in milliseconds)
    timeoutIdle: 10000,
}
```
## Connection

Regent Connections are the lowest form of communication between Regent proper
and the underlying technologies. In the case of PostgreSQL, this means
[node-postgres]; and in the case of MySQL, this means [mysql].

## Query Builder

## Record

[System Configuration]: Installation#configuration-system
[mysql]: https://github.com/mysqljs/mysql
[node-postgres]: https://github.com/brianc/node-postgres
