## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## ExpGolomb

- [ExpGolomb.encode](#expgolombencode)(value:UINT32):BinaryString
- [ExpGolomb.decode](#expgolombdecode)(value:BinaryString):UINT32

## ExpGolomb.encode

ExpGolomb.encode(**value**:UINT32):BinaryString は、**value** を Exponential-Golomb で符号化します。

```js
ExpGolomb.encode(3)       // -> "00100"

ExpGolomb.encode(65536)   // -> "000000000000000010000000000000001"

ExpGolomb.encode(131070)  // -> "000000000000000011111111111111111"
```

## ExpGolomb.decode 

ExpGolomb.decode(**value**:BinaryString):UINT32 は、Exponential-Golomb で符号化された **value** を元に戻します。
 
```js
ExpGolomb.decode("00100") // -> 3

ExpGolomb.decode("000000000000000010000000000000001") // -> 65536

ExpGolomb.decode("000000000000000011111111111111111") // -> 131070 
```
