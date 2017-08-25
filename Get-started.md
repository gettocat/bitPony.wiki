# bitPony


## Overview
library bitPony used for parsing binay data into bitcoin objects, like transactions, blocks, bitcoin messages, and simple types like var_int, var_str and hash.

## Features
* extending
* small
* simple usage
* test coverege

## Start

Require library: 
```javascript
var bitPony = require('bitpony')
```

```javascript
//default usage
//read buffer
var object = bitPony[type].read(buffer)

//write to buffer
var buffer = bitPony[type].write(param1, params2, ...);
```

## Available Types
### Simple types
* uint8
* uint16
* uint32
* uint64

### Bitcoin primitives
* var_int
* char
* string
* hash

### Compound types
* tx_in
* tx_out
* tx
* header
* block

## usage
This library have 3 type of usage:
* default, as function
* stack reader/writer
* read\write from buffer

### default
```javascript
//default usage
//read buffer
var object = bitPony[type].read(buffer)

//write to buffer
var buffer = bitPony[type].write(param1, params2, ...);
```

### stack reader/writer
Stack reader can be used with stack script. You can make own package using script language. **Stack rw do not implementing extending types!**
example of usage:

```javascript
//read

var script = {
'version': 'uint32',
'in_count': 'var_int',
'in_first': 'tx_in',
'out_count': 'var_int',
'out_first': 'tx_out',
'out_second': 'tx_out',
'lock_time': 'uint32',
};

var stack = new bitPony.stackReader(buffer, script)
var res = stack.getResult();//return object with keys from script and parsed values
```

```javascript
//write
var script = [
    ['uint32', b.version],//type, param1,param2,...(if have)
    ['hash', b.prev_block],
    ['hash', b.merkle_root],
    ['uint32', b.timestamp],
    ['uint32', b.bits],
    ['uint32', b.nonce],
    ['var_int', 0]
];
var stack = new bitPony.stackWriter(buff, script);
var res = stack.getResult();//will return Buffer object
```

### reader/writer stream
Reader and Writer object can be used to parse types instantly from buffer. **Stack rw do not implementing extending types!**

```javascript
//read
var stream = new bitPony.reader(buffer_object);

var results = [];
//read uint32,char[32],var_string, var_int and put results in array 
var res = stream.uint32(0);
result.push(res.result);
res = stream.char(32, res.offset);
result.push(res.result);
res = stream.string(res.offset);
result.push(res.result);
res = stream.var_int(res.offset);
result.push(res.result);
```

```javascript
//write
var stream = new bitPony.writer(buffer_object);
stream.uint32(1, true);//true means - append to buffer, if false - need to use res.result as buffer and append to prev, like in read stream
stream.vector_tx_in(tx.in, true);
stream.vector_tx_out(tx.out, true);
stream.uint32(tx.lock_time, true);

stream.getBuffer() //return buffer object
```



