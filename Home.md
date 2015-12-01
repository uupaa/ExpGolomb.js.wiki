ExpGolomb.js は、https://en.wikipedia.org/wiki/Exponential-Golomb_coding の実装です。

Exponential-Golomb_coding は、身近なところですと、H.264/AVC の NAL Unit (SPS) のデコードなどで使われています。

```js

ExpGolomb.encode(3)       // -> "00100"
ExpGolomb.decode("00100") // -> 3

```