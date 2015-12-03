## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## ExpGolomb

- [ExpGolomb.encode](#expgolombencode)(value:UINT32|INT32, signed:Boolean = false):BinaryString
- [ExpGolomb.decode](#expgolombdecode)(value:BinaryString, signed:Boolean = false):UINT32|INT32

## ExpGolomb.encode

ExpGolomb.encode(**value**:UINT32|INT32, **signed**:Boolean = false):BinaryString は、**value** を Exponential-Golomb でエンコードします。

**signed** = true を指定すると、signed としてエンコードします。

```js
ExpGolomb.encode(3)       // -> "00100"

ExpGolomb.encode(65536)   // -> "000000000000000010000000000000001"

ExpGolomb.encode(131070)  // -> "000000000000000011111111111111111"
```

## ExpGolomb.decode 

ExpGolomb.decode(**value**:BinaryString, signed:Boolean = false):UINT32|INT32 は、Exponential-Golomb でエンコードされた **value** を元に戻します。

**signed** = true を指定すると、signed の値としてデコードします。

```js
ExpGolomb.decode("00100") // -> 3

ExpGolomb.decode("000000000000000010000000000000001") // -> 65536

ExpGolomb.decode("000000000000000011111111111111111") // -> 131070 
```
