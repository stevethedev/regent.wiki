Regent's Query Builder provides a convenient interface for creating and running
database queries independently of the underlying technologies. It is designed
to work in all of the supported databases, and can be used to complete most
database operations. It can also execute queries without any concern or regard
for how the underlying technology behaves.

The Regent Query Builder uses PDO parameter binding to protect your application
against SQL Injection attacks, and will not add support for any SQL platform
that does not allow this paradigm.

1. [Retrieving Results]
    1. [Retrieve All Rows]
    1. [Retrieve One Row]
    1. [Retrieve One Column]
    1. [Retrieve One Value]
1. [Throttling Results]
    1. [Chunking]
    1. [Iterating]
1. [Aggregates]

## Retrieving Results
[Retrieving Results]: #retrieving-results

You may use the ```table()``` method on Regent's ```db()``` to begin a query.

### Retrieve All Rows
[Retrieve All Rows]: #retrieving-results_retrieve-all-rows

You may use the ```get()``` method to send the SELECT query. This function
returns a [Regent Collection] of Record objects.

```javascript
const users = await regent.db().table('users').get();
```

### Retrieve One Row
[Retrieve One Row]: #retrieving-results_retrieve-one-row

You may use the ```first()``` and ```last()``` methods to get the first and 
last records (respectively) from the query. These functions returns a Record
object, or ```null``` if no record was found.

```javascript
// gets the first record from the query
const firstUser = await regent.db().table('users').first();

// gets the last record from the query
const lastUser = await regent.db().table('users').last();
```

**NOTE:** Regent does not apply default sorting underneath this behavior. If
you do not set a sort-order on the table, then results will be returned in
whatever order the underlying technology decides. Since not all databases
guarantee that unsorted results will always be returned in the same order,
Regent does not guarantee this behavior either.

### Retrieve One Column
[Retrieve One Column]: #retrieving-results_retrieve-one-column

You may use the ```pluck()``` method to get the one column from the table. This
returns the results in a Regent Collection.

```javascript
const userNames = await regent.db().table('users').pluck('name');
```

### Retrieve One Value
[Retrieve One Value]: #retrieving-results_retrieve-one-value

You may retrieve one value from the first row by using the ```value()```
method. This returns whatever value is stored in that row/column intersection,
or else ```null``` if no value was found.

```javascript
const userName = await regent.db().table('users').value('name');
```

## Throttling Results
[Throttling Results]: #throttling-results

If you're working with extremely large data sets, it may be useful to process
results in smaller batches. There are a few ways to handle this. One involves
processing one result at a time, and the other involves processing results in
batches. Experiment with each method to see which one best suits your needs.

**NOTE**: Throttling methods are asynchronous by default, and require some
special care when executing them. Chunks are returned as Promises if they are
returned as iterables, and need to be resolved before they can be used.

### Chunking
[Chunking]: #throttling-results_chunking

Chunking results is useful if you want to break a large query into segments,
and then carry out operations on each segment before continuing to the next.

The safest option is to use the function-parameter variant. This reduces the
risk of race-conditions and other undesirable asynchronous behaviors by
grouping the entire process into one wrapper function. Since this returns a
Promise, this method can be used to pause execution until the batch
is complete.

```javascript
regent.db().table('users').chunk(100, (users, batchNumber) => {
    users.forEach((user) => {
        // Do things with each user
    });

    // Returning Boolean(false) terminates the loop
    return false;
});
```

However, if there is a need for more advanced processing, then the callback
parameter may be omitted and the system will return an iterable. Note that you
should call ```iterator.done()``` when you are finished with the loop, or else
the database may not terminate the connection.

```javascript
const iterator = regent.db().table('users').chunk(100);
for (const userPromise of iterator) {
    const users = await userPromise; // Convert the promise into a collection
    users.forEach((user) => {
        // Do things with each user
    });
}
iterator.done();
```

### Iterating
[Iterating]: #throttling-results_iterating

Iterating is a special kind of chunking that processes one record at a time.
Like chunking, iterating supports the function and looping variants. Note,
however, that this may be less efficient than chunking because it processes
each record individually in a separate function.

```javascript
regent.db().table('users').iterator((user, userNumber) => {
    // Do things with each user

    // Returning Boolean(false) terminates the loop
    return false;
});
```

```javascript
const iterator = regent.db().table('users').iterator();
for (const userPromise of iterator) {
    const user = await userPromise;
    // Do things with the user
}
iterator.done();
```

## Aggregates
[Aggregates]: #aggregates

The query builder also provides a variety of aggregate methods that you may use
when constructing your query:

```javascript
const userCount = await regent.db().table('users').count().value();
const sold      = await regent.db().table('orders').sum('number').value();
const prices    = await regent.db().table('orders')
    .max('price', 'max')
    .min('price', 'min')
    .avg('price', 'avg')
    .first();
```

[Regent Collection]: Data%20Structures#regent-collection
