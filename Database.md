[Issue #79](/stevethedev/regent/issues/79)

Modern websites and applications almost always need some kind of database to
function. Regent recognizes this as a need, and so provides a set of integrated
database abstraction tools to make handling the database easier.

1. [Getting Started]
1. [Configuration]
    1. [Application Configuration Options]
    1. [Database Configuration]
    1. [Configuration Options]
        1. [Basic Configuration Options]
        1. [MariaDB/MySQL Options]
        1. [PostgreSQL Options]
1. [Connections]
    1. [Running Raw SQL Queries]
        1. [Running an INSERT Statement]
        1. [Running an UPDATE Statement]
        1. [Running a DELETE Statement]
        1. [Running a SELECT Statement]
        1. [Running a General Statement]
    1. [Transactions]
1. [Database Events]
    1. [Client Acquisition]
    1. [Client Connection]
    1. [Client Disconnection]
    1. [Client Error]
    1. [Query Listeners]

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

### Application Configuration Options
[Application Configuration Options]: #configuration_application-configuration-options

A database connection can be defined in the [Application Configuration], under
```database.connection```. This value should correspond to a definition in the
system configuration file, under ```Database```.

```javascript
module.exports.database = {
    // List of named connections available to the application
    connections: [
        'some-connection',
        'other-connection',
    ],

    // The name of the connection to use by default
    default: 'default-connection',
};
```


### Database Configuration
[Database Configuration]: #configuration_database-configuration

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
[Configuration Options]: #configuration_configuration-options

#### Basic Configuration Options
[Basic Configuration Options]: #configuration_configuration-options_basic-configuration-options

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
[MariaDB/MySQL Options]: #configuration_configuration-options_mariadb-mysql-options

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
[PostgreSQL Options]: #configuration_configuration-options_postgresql-options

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

A default connection is identified in the [Application Configuration]. The
default database can be accessed using the `connection()` method on a
Regent instance:

```javascript
// On the default connection: "SELECT * FROM my_table"
regent.db().select('select * from my_table');
```

Specific database instances can be accessed using the `connection()` method
with a parameter:

```javascript
// On the "postgres" connection: "SELECT * FROM my_table"
regent.db('postgres').select('select * from my_table');
```

### Running Raw SQL Queries
[Running Raw SQL Queries]: #connections_running-raw-sql-queries

Once a database configuration is complete, then queries may be run from that
connection. For example:

```javascript
const HttpController = requireApp('http/controller');

class UserController extends HttpController {
    async index() {
        const users = await this.getRegent().db().select(
            'select * from users where active = ?',
            [ true ]
        );
        return this.view('users.njk', { users });
    }
}
```

The `select()` function indicates that the query should be routed through the
"read" connection. The first argument passed to the `select()` method is the
raw SQL query to be sent. The second parameter to the `select()` method is the
array of values to pass into the database.

The results of the `select()` method will always return a [Regent Collection]
of Record objects. Records are a basic interface used to communicate with the
database. In order to pull content from the record, the ```getAttribute()```
method should be used.

```django
<h1>Users</h1>
<ul>
{% for user in users %}
    <li>{{ user.getAttribute('name') }}</li>
{% else %}
    <li>There are no users to display</li>
{% endfor %}
</ul>
```

#### Running an INSERT Statement
[Running an INSERT Statement]: #connections_running-raw-sql-queries_running-an-insert-statement

To execute a SQL ```INSERT``` statement, you may use the ```insert()``` method.
This method implies a *write* connection, and returns a boolean to indicate
success or failure.

```javascript
regent.db().insert(
    'insert into users (id, name) values (?, ?)',
    [ 1, 'Steve' ],
);
```

#### Running an UPDATE Statement
[Running an UPDATE Statement]: #connections_running-raw-sql-queries_running-an-update-statement

To execute a SQL ```UPDATE``` statement, you may use the ```update()``` method.
This method implies a *write* connection, and returns an integer indicating the
number of records updated.

```javascript
regent.db().update(
    'update users set name = ? where id = ?',
    [ 'Jena', 5 ],
);
```

#### Running a DELETE Statement
[Running a DELETE Statement]: #connections_running-raw-sql-queries_running-a-delete-statement

To execute a SQL ```DELETE``` statement, you may use the ```delete()``` method.
This method implies a *write* connection, and returns an integer indicating the
number of records removed.

```javascript
regent.db().delete(
    'delete from users where id IN (?, ?, ?)',
    [ 3, 5, 7 ],
);
```

#### Running a SELECT Statement
[Running a SELECT Statement]: #connections_running-raw-sql-queries_running-a-select-statement

To execute a SQL ```SELECT``` statement, you may use the ```select()``` method.
This method implies a *read* connection, and returns a [Regent Collection] of
[Record] objects representing the selected records.

```javascript
regent.db().select(
    'select * from users where id IN (?, ?, ?)',
    [ 3, 5, 7 ],
);
```

#### Running a General Statement
[Running a General Statement]: #connections_running-raw-sql-queries_running-a-general-statement

To execute a generic SQL Statement, you may use the ```statement()``` method.
This method implies a *write* connection, and returns no value.

```javascript
regent.db().statement('drop table users');
```

### Transactions
[Transactions]: #connections_transactions

In SQL Databases, Transactions are a technique for grouping many queries
together as a single entity. Currently, Regent does not provide special support
for transactions; but specialized support is a planned feature.

To track this issue, see [Regent-77](/stevethedev/regent/issues/77)

## Database Events
[Database Events]: #database-events

The Database instance emits several events through the parent Regent instance.

### Client Acquisition
[Client Acquisition]: #database-events_client-acquisition

When a new database client is acquired, the `db-acquire` event is emitted.

```javascript
regent.getEmitter().on('db-acquire', (connection, client) => {
    connection; // The Regent Connection
    client;     // The raw client object
});
```

When a database client is removed from the pool, the `db-remove` event
is emitted.

```javascript
regent.getEmitter().on('db-remove', (connection, client) => {
    connection; // The Regent Connection
    client;     // The raw client object
});
```

### Client Connection
[Client Connection]: #database-events_client-connection

When a database client connects to the database, the `db-connect` event is
emitted.

```javascript
regent.getEmitter().on('db-connect', (connection, client) => {
    connection; // The Regent Connection
    client;     // The raw client object
});
```

Before connecting, the 'db-connecting' event is emitted.

```javascript
regent.getEmitter().on('db-connecting', (connection, config) => {
    connection; // The Regent Connection
    config;     // The configuration object used to create a connection
});
```

If a connection fails, then the 'db-connect-fail' event is emitted.

```javascript
regent.getEmitter().on('db-connect-fail', (error, connection) => {
    error;      // The error reported by the database
    connection; // The Regent Connection
});
```

### Client Disconnection
[Client Disconnection]: #database-events_client-disconnection

When a database client disconnects from the database, the `db-disconnect` event
is emitted.

```javascript
regent.getEmitter().on('db-disconnect', (connection) => {
    connection; // The Regent Connection
});
```

When a database client starts disconnecting from the database, the
`db-disconnecting` event is emitted.

```javascript
regent.getEmitter().on('db-disconnecting', (connection) => {
    connection; // The Regent Connection
});
```

When a database client fails to disconnect from the database, the
`db-disconnect-fail` event is emitted.

```javascript
regent.getEmitter().on('db-disconnect-fail', (error, connection) => {
    error;      // The error reported by the database
    connection; // The Regent Connection
});
```

### Client Error
[Client Error]: #database-events_client-error

When an error occurs within the database, the `db-error` event is emitted.

```javascript
regent.getEmitter().on('db-error', (error, connection, client) => {
    error;      // The error reported by the database
    connection; // The Regent Connection
    client;     // The raw client object
});
```

### Query Listeners
[Query Listeners]: #database-events_query-listeners

When a query is executed, the `db-query-before` event is triggered immediately
before the query execution, and the `db-query-after` event is triggered
immediately after the query execution.

```javascript
regent.getEmitter().on('db-query-before', ({ bound, query, time }) => {
    bound; // The bound arguments for the query, in an array
    query; // The query string
    time;  // The time the query was prepared for processing
});

regent.getEmitter().on('db-query-after', (rows) => {
    rows;  // The raw rows response being returned by the Connection.
});
```

[Application Configuration]: Installation#configuration-application
[Regent Collection]: Data%20Structures#regent-collection
[System Configuration]: Installation#configuration-system
[mysql]: https://github.com/mysqljs/mysql
[node-postgres]: https://github.com/brianc/node-postgres
