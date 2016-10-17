**Declaration**

- `jinq().all(whereCallback)`
- `jinq().all(whereString)`

**Parameters**

- `whereCallback(element, index)`
- `whereString` 

**Returns**
A boolean value that will be true if all elements match the criteria in the whereCallback.

**Example**

    // Check if all elements are `isDown`
    .all(function(o){ return o.isDown }).toArray();
    .all('isDown').toArray();