# CHUNKS_MANIFEST · givegpt.rar · base64 分块（9 块）

**目标文件**：`givegpt.rar`，52700 字节，SHA-256 `ac558588c69e73d13305f67d2e13dc39e07119f6cdf48f8f59998acc2c368909`。
**拼法**：按 part01 → part09 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 70268 个字符的 base64 串；`base64.b64decode(...)` 后应为 52700 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `17407ca494a39fb0a45a8290b948b096b494626ce1875295235fc2d9620259b2` | 6000 | `bead186b119bf4589de12f736068093a5563d332206457b5f9d364cf46526879` |
| `part02.txt` | 8000 | `55ba0095bd5f1195fc9ca400a8f084a9292f1fdd819a438aec84ee24c0823400` | 6000 | `5a98070625b2fed264686ec9f2b46df61cb391f6ccdba5d740215b72286a5ff3` |
| `part03.txt` | 8000 | `8c3d359bc7b30fca92094fe69532a92d2a31b18ad277710f74b824c5f3eef82d` | 6000 | `abb084e68fe847c64535e687cc4d3b785fbba2e1abdb2ee5506742a42e05a2dd` |
| `part04.txt` | 8000 | `3fc7eb9e5a99d8b18464096f9e5d7e9629118c8d0a66df462fc48a81fd9045ab` | 6000 | `c2ff95885f3e8acfac333d5befcb1bd39e7f1b322d3d07081d01e6efb0f70049` |
| `part05.txt` | 8000 | `5b2ad73d10006a0f329b62f150f8e4c79ef113ca0bfe41b50e54ba0255b479f8` | 6000 | `82aec90a42a4442ceddc9e619e9882cf5c2519c3e9a09dcdcd9f76578bae7f76` |
| `part06.txt` | 8000 | `053d60349b2c718e8276622cbae0b1bd7b04df71762e57eaa1ae52c4c96cb98d` | 6000 | `0c166c2fa3905dac429b2a860d990aeb1ed4b886bb16599bdb19e14162666f68` |
| `part07.txt` | 8000 | `b93bb8272d1896f25e37f0bf6ac393f7faf7d96f831c237c75d89946fffb555d` | 6000 | `e070995b7abea3bf6048b7bf1a422a13348dc114b0a0f21fb19a857469478431` |
| `part08.txt` | 8000 | `76def7a47b10c56fbab3ad742c2035483cef8454aee105941961f91c69ac4aa1` | 6000 | `52961653c0d50b927c39e04241b65cd7f2e64345037c3e5e8f73a3a91352dc66` |
| `part09.txt` | 6268 | `630c4c5ed1c7f7de0970e51acda075f45547b4348d69cb688798ce5891c36408` | 4700 | `57e589f1c71db4eedf585615d88c76c6e12364498de9222b39f9e7a1197cb03b` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "17407ca494a39fb0a45a8290b948b096b494626ce1875295235fc2d9620259b2", "decoded_bytes": 6000, "decoded_sha256": "bead186b119bf4589de12f736068093a5563d332206457b5f9d364cf46526879"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "55ba0095bd5f1195fc9ca400a8f084a9292f1fdd819a438aec84ee24c0823400", "decoded_bytes": 6000, "decoded_sha256": "5a98070625b2fed264686ec9f2b46df61cb391f6ccdba5d740215b72286a5ff3"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "8c3d359bc7b30fca92094fe69532a92d2a31b18ad277710f74b824c5f3eef82d", "decoded_bytes": 6000, "decoded_sha256": "abb084e68fe847c64535e687cc4d3b785fbba2e1abdb2ee5506742a42e05a2dd"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "3fc7eb9e5a99d8b18464096f9e5d7e9629118c8d0a66df462fc48a81fd9045ab", "decoded_bytes": 6000, "decoded_sha256": "c2ff95885f3e8acfac333d5befcb1bd39e7f1b322d3d07081d01e6efb0f70049"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "5b2ad73d10006a0f329b62f150f8e4c79ef113ca0bfe41b50e54ba0255b479f8", "decoded_bytes": 6000, "decoded_sha256": "82aec90a42a4442ceddc9e619e9882cf5c2519c3e9a09dcdcd9f76578bae7f76"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "053d60349b2c718e8276622cbae0b1bd7b04df71762e57eaa1ae52c4c96cb98d", "decoded_bytes": 6000, "decoded_sha256": "0c166c2fa3905dac429b2a860d990aeb1ed4b886bb16599bdb19e14162666f68"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "b93bb8272d1896f25e37f0bf6ac393f7faf7d96f831c237c75d89946fffb555d", "decoded_bytes": 6000, "decoded_sha256": "e070995b7abea3bf6048b7bf1a422a13348dc114b0a0f21fb19a857469478431"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "76def7a47b10c56fbab3ad742c2035483cef8454aee105941961f91c69ac4aa1", "decoded_bytes": 6000, "decoded_sha256": "52961653c0d50b927c39e04241b65cd7f2e64345037c3e5e8f73a3a91352dc66"}, {"part": "part09.txt", "chars": 6268, "text_sha256": "630c4c5ed1c7f7de0970e51acda075f45547b4348d69cb688798ce5891c36408", "decoded_bytes": 4700, "decoded_sha256": "57e589f1c71db4eedf585615d88c76c6e12364498de9222b39f9e7a1197cb03b"}]
```

