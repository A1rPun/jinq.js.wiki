**Declaration**

    jinq().aggregate(aggregateCallback, seed)

**Parameters**

- `aggregateCallback(previousElement, nextElement, index)` return a value which will be passed into the next callback
- `seed` the start value

**Example**

    // Returns the sum of all elements
    .aggregate(function(a, b){ return a + b }, 0).toArray();