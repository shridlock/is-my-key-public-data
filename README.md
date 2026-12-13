# The list for is-my-key-public

This repository holds only the list that the page [is-my-key-public](https://github.com/shridlock/is-my-key-public) reads. The page, its source and the method are in that repository.

- `all.bin` is the whole list: 6 bytes per address, sorted, no repeats. The 6 bytes are the first 6 bytes of SHA-256 of the address text (bech32 in lower case).
- `d/000.bin` to `d/fff.bin` are the same list cut by its first 12 bits. Every piece has the same size, also after the host compresses it. A piece is a body and then 32 bytes of SHA-256 of the body. The body is 4 bytes of count, 4 bytes of the block of the list, the fingerprints and zeros. In the file the body is mixed (XOR) with a fixed public stream of bytes, SHA-256 of `mask NAME I` for I = 0, 1, 2 and so on. That hides nothing. It only keeps the host from compressing the file, so that the size of a reply does not tell which piece it was.
- `meta.json` gives the block, its time, the count, the SHA-256 of `all.bin` and the piece size.

The list holds no balances and no names. Everything in it can be recomputed from the public chain. It comes with no warranty and it is not advice.

| Date | Block of the list | Addresses | SHA-256 of `all.bin` |
|---|---:|---:|---|
| 2026-12-06 | 978,760 | 9,062,350 | `b41555e65388924ec690ca9f7a9d2dfdfb06e83ace5caae0ced20c1a9385b1f3` |
| 2026-12-06 | 979,025 | 9,055,242 | `0d4d37128f048e75f15703178f4861a6b6e09ee2da147d9da7a2e02694c064fc` |
| 2026-12-07 | 979,107 | 9,064,840 | `fa21190942ed0f88997dd49ddaa1f8db4b6c261ad92ddf774655e7e693b6b8c2` |
| 2026-12-07 | 979,179 | 9,075,386 | `000400ad7bd581708c917883e421800ecb64030c1a67de4cbeb96e64c2ddf4cf` |
| 2026-12-13 | 979,912 | 9,065,798 | `727d5ccc8f2541cc4d25102e0c2662ae8d2355046452fb4981d08f65a8e4ae0b` |
| 2026-12-13 | 979,951 | 9,067,548 | `225f777ed818f60a35e9709a75f6675c54cf5f37a57ea76095b0310745d770b1` |
