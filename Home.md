ExpGolomb.js は、https://en.wikipedia.org/wiki/Exponential-Golomb_coding の実装です。

Exponential-Golomb_coding は、身近なところですと、H.264/AVC の NAL Unit (SPS) のデコードなどで使われています。

```js

ExpGolomb.encode(3)       // -> "00100"
ExpGolomb.decode("00100") // -> 3

ExpGolomb.encode(65536)   // -> "000000000000000010000000000000001"
ExpGolomb.decode("000000000000000010000000000000001") // -> 65536

ExpGolomb.encode(131070)  // -> "000000000000000011111111111111111"
ExpGolomb.decode("000000000000000011111111111111111") // -> 131070
 
```