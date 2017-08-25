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

### usage
This library have 3 type of usage:
* default, as function
* stack reader/writer
* read\write from buffer