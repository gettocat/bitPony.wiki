# Complex types list

* tx_in
* tx_out
* tx
* header / blockheader
* block

This is bitcoin data types. In bitPony exist some net messages, like version, getheaders, headers and reject.

## Vectors of complex types

Complex types can be a vector.
Vector of complex types look like:
```var_int + obj[]```

Where var_int containt numbers of obj, obj[] is a array of serialized objects of complex type.

## vector types
You can use vector types in stack and stream objects:


### stack reader/writer and vectors


```javascript
//vector.* return array of object

var script = {
'tx_in_list': 'vector.tx_in',
'tx_out_list':'vector.tx_out',
'tx_list':'vector.tx',
'net_addr_list':'vector.net_addr',//not tested
'blockheaderlist':'vector.header',
'invlist':'vector.inv'//not tested
};

var stack = new bitPony.stackReader(buffer, script)
var res = stack.getResult();//return object with keys from script and parsed values
```

```javascript
//to write vector. need use array of object as param
var script = [
    ['vector.tx_in', arr],
    ['vector.tx_out', arr],
    ['vector.tx', arr],
    //do not have another types of vector for read, but you can extend your own type. (extends section)
];
var stack = new bitPony.stackWriter(buff, script);
var res = stack.getResult();//will return Buffer object
```

### reader/writer stream and vectors

```javascript
var stream = new bitPony.reader(buffer_object);

var results = [];
var res = stream.vector_tx(0);
result.push(res.result);
res = stream.vector_tx_in(255);
result.push(res.result);
res = stream.vector_tx_out(res.offset);
result.push(res.result);
res = stream.vector_header(res.offset);
result.push(res.result);
```

```javascript
//write
var stream = new bitPony.writer(buffer_object);
stream.vector_tx_in(tx.in, true);
stream.vector_tx_out(tx.out, true);
stream.vector_tx(txlist, true);

stream.getBuffer() //return buffer object
```

