Modern websites and applications almost always need some kind of database to
function. Regent recognizes this as a need, and so provides a set of integrated
database abstraction tools to make handling the database easier.

1. [Getting Started]
1. [Configuration]
    1. [Database Configuration]
    1. [Configuration Options]
        1. [Basic Configuration Options]
        1. [MariaDB/MySQL Options]
        1. [PostgreSQL Options]
1. [Connections]
    1. [Running Raw SQL Queries]

## Getting Started
[Getting Started]: #getting-started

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
[Configuration]: #configuration

Database connections are configured in the [System Configuration] when
instantiating Regent.

### Database Configuration
[Database Configuration]: #database-configuration

Regent supports three basic configurations for reading and writing to/from the
database, depending on how the "read", "write", and "options" fields are set.

1. **Simple Connections** &mdash; where all queries are to the same database, 
    can be used when only one database exists. Omit the `Database.read` and
    `Database.write` configuration properties to use a simple connection.
2. **Read/Write Connections** &mdash; where SELECT statements are routed to the 
    Read Connection and INSERT, UPDATE, and DELETE statements are routed to the
    Write Connection &mdash; uses the `Database.read` and `Database.write`
    objects to differentiate between the connections (see below).
3. **Hybrid Connections** &mdash; which follow the Read/Write paradigm, but 
    which only use one database &mdash; can be used to place a special
    restriction on Read and Write queries.

If a Read/Write or Hybrid connection is elected, then attributes from the
`options` field will be copied over to the `read` and `write` connections to
fill in any missing information.

```javascript
module.exports.Database = {
    postgres: {
        driver: 'PostgreSQL',
        options: {
            database: 'regent',
            password: 'regent',
            username: 'regent',
        },
        read: {
            host: '192.168.1.1',
            maxClients: 10,
        },
        write: {
            host: '192.168.1.2',
            maxClients: 1,
        },
    }
}
```

### Configuration Options
[Configuration Options]: #configuration-options

#### Basic Configuration Options
[Basic Configuration Options]: #basic-configuration-options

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

#### MariaDB/MySQL Options
[MariaDB/MySQL Options]: #mariadb-mysql-options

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

#### PostgreSQL Options
[PostgreSQL Options]: #postgresql-options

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

## Connections
[Connections]: #connections

A default connection is identified in the [Application Configuration], under
`db`. The default database can be accessed using the `connection()` method on
a Regent instance:

```javascript
// On the default connection: "SELECT * FROM my_table"
regent.db().read('my_table').get();
```

Specific database instances can be accessed using the `connection()` method
with a parameter:

```javascript
// On the "postgres" connection: "SELECT * FROM my_table"
regent.db('postgres').read('my_table').get();
```

### Running Raw SQL Queries
[Running Raw SQL Queries]: #running-raw-sql-queries

Once a database configuration is complete, then queries may be run from that
connection. For example:

```javascript
const HttpController = requireApp('http/controller');

class UserController extends HttpController {
    async index() {
        const users = await this.getRegent().db().read(
            'select * from users where active = {0}',
            [ true ]
        );
        return this.view('users.njk', { users });
    }
}
```

The `read()` function indicates that the query should be routed through the
"read" connection &mdash; a corresponding `write()` function can be used to
pick the write database. The first argument passed to the `read()` method is
the raw SQL query to be sent. The second parameter to the `read()` method is
the array of values to pass into the database.

The results of the ```read()``` method will always return a [Regent Collection]
of Record objects. Records are a basic interface used to communicate with the
database. In order to pull content from the record, the `attribute()` method
should be used.

```javascript
<h1>Users</h1>
<ul>
{% for user in users %}
    <li>{{ user.getAttribute('name') }}</li>
{% else %}
    <li>There are no users to display</li>
{% endfor %}
</ul>
```

## Query Builder

## Record

[Application Configuration]: Installation#configuration-application
[Regent Collection]: Data%20Structures#regentcollection
[System Configuration]: Installation#configuration-system
[mysql]: https://github.com/mysqljs/mysql
[node-postgres]: https://github.com/brianc/node-postgres
