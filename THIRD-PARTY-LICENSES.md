<!--
  G-Tracker v2 실행 파일(g-tracker-v2.exe · G-Tracker-v2-Setup.exe)에 함께 담기는 제3자 구성 요소의 라이선스 고지.
  표와 licenses/THIRD-PARTY-NOTICES.txt 는 Cargo.lock 에서 만든다 — 앱 · 설치기의 배포 의존(cargo tree -e normal,
  x86_64-pc-windows-msvc)과 각 크레이트 패키지에 든 LICENSE 파일. 라이브러리를 올리면 둘 다 다시 만든다.
-->

# 제3자 라이선스 고지

G-Tracker v2 실행 파일에는 아래 제3자 오픈소스 라이브러리가 함께 컴파일되어 있습니다.
각 라이선스를 준수하며, 저작권 표시와 라이선스 전문은
[`licenses/THIRD-PARTY-NOTICES.txt`](licenses/THIRD-PARTY-NOTICES.txt) 에 모아 두었습니다.

- 모두 **허용형 라이선스**(MIT · Apache-2.0 · BSD · Unicode-3.0 · Zlib 등)입니다. **GPL · LGPL 구성 요소는 없습니다.**
- 여러 라이선스 중 고를 수 있는 라이브러리(예: `MIT OR Apache-2.0`)는 그중 하나를 따릅니다.
- 라이브러리는 수정하지 않고 crates.io 에 올라온 그대로 씁니다.

---

## GPUI

화면을 그리는 라이브러리입니다. [Zed](https://zed.dev) 편집기를 위해 만들어졌고, crates.io 에 `gpui-pre` 라는 이름으로
올라온 판을 씁니다.

- **라이선스** — Apache License 2.0
- **저작권** — Copyright 2022 - 2025 Zed Industries, Inc.
- **소스** — https://github.com/zed-industries/zed
- **담긴 크레이트** — `gpui-pre` 와 그 하위 크레이트(`gpui-pre-*`) 0.3.12
- **라이선스 전문** — `licenses/THIRD-PARTY-NOTICES.txt` 의 gpui-pre 항목 (원문: https://www.apache.org/licenses/LICENSE-2.0)

## gpui-kit

GPUI 확장 모듈입니다. 함께 쓸 GPUI 판을 맞춰 줍니다.

- **라이선스** — Apache License 2.0
- **저작권** — Copyright 2024 - 2026 Longbridge
- **소스** — https://github.com/longbridge/gpui-kit
- **담긴 크레이트** — `gpui-kit` · `gpui-base` 0.9.1

---

## 함께 싣지 않는 것

- **Npcap** — 패킷을 잡는 드라이버입니다. G-Tracker v2 는 Npcap 을 **재배포하지 않습니다.** 사용자가 직접
  [npcap.com](https://npcap.com) 에서 받아 설치하며, 앱은 설치된 것을 불러 쓰기만 합니다.
- **Microsoft Edge WebView2 런타임** — 「홈페이지」 창에 씁니다. Windows 에 들어 있는 것을 빌려 쓰고, 함께 싣지 않습니다.
- **글꼴** — Windows 에 깔린 글꼴을 이름으로만 씁니다.

---

## 연락처

라이선스 문의는 아래로 보내 주세요.

- **이메일** — ghj667067@gmail.com

## 전체 목록 (372개)

| 크레이트 | 판 | 라이선스 | 출처 |
|---|---|---|---|
| `accesskit` | 0.24.1 | MIT OR Apache-2.0 | [github.com/AccessKit/accesskit](https://github.com/AccessKit/accesskit) |
| `accesskit_consumer` | 0.38.0 | MIT OR Apache-2.0 | [github.com/AccessKit/accesskit](https://github.com/AccessKit/accesskit) |
| `accesskit_windows` | 0.34.0 | MIT OR Apache-2.0 | [github.com/AccessKit/accesskit](https://github.com/AccessKit/accesskit) |
| `adler2` | 2.0.1 | 0BSD OR MIT OR Apache-2.0 | [github.com/oyvindln/adler2](https://github.com/oyvindln/adler2) |
| `aead` | 0.5.2 | MIT OR Apache-2.0 | [github.com/RustCrypto/traits](https://github.com/RustCrypto/traits) |
| `aes` | 0.8.4 | MIT OR Apache-2.0 | [github.com/RustCrypto/block-ciphers](https://github.com/RustCrypto/block-ciphers) |
| `aes-gcm` | 0.10.3 | Apache-2.0 OR MIT | [github.com/RustCrypto/AEADs](https://github.com/RustCrypto/AEADs) |
| `aho-corasick` | 1.1.5 | Unlicense OR MIT | [github.com/BurntSushi/aho-corasick](https://github.com/BurntSushi/aho-corasick) |
| `anyhow` | 1.0.104 | MIT OR Apache-2.0 | [github.com/dtolnay/anyhow](https://github.com/dtolnay/anyhow) |
| `arrayref` | 0.3.9 | BSD-2-Clause | [github.com/droundy/arrayref](https://github.com/droundy/arrayref) |
| `arrayvec` | 0.7.8 | MIT OR Apache-2.0 | [github.com/bluss/arrayvec](https://github.com/bluss/arrayvec) |
| `async-channel` | 2.5.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-channel](https://github.com/smol-rs/async-channel) |
| `async-executor` | 1.14.1 | Apache-2.0 OR MIT | [github.com/smol-rs/async-executor](https://github.com/smol-rs/async-executor) |
| `async-fs` | 2.2.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-fs](https://github.com/smol-rs/async-fs) |
| `async-io` | 2.6.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-io](https://github.com/smol-rs/async-io) |
| `async-lock` | 3.5.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-lock](https://github.com/smol-rs/async-lock) |
| `async-net` | 2.0.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-net](https://github.com/smol-rs/async-net) |
| `async-process` | 2.5.0 | Apache-2.0 OR MIT | [github.com/smol-rs/async-process](https://github.com/smol-rs/async-process) |
| `async-task` | 4.7.1 | Apache-2.0 OR MIT | [github.com/smol-rs/async-task](https://github.com/smol-rs/async-task) |
| `atomic-waker` | 1.1.2 | Apache-2.0 OR MIT | [github.com/smol-rs/atomic-waker](https://github.com/smol-rs/atomic-waker) |
| `backtrace` | 0.3.77 | MIT OR Apache-2.0 | [github.com/rust-lang/backtrace-rs](https://github.com/rust-lang/backtrace-rs) |
| `base64` | 0.22.1 | MIT OR Apache-2.0 | [github.com/marshallpierce/rust-base64](https://github.com/marshallpierce/rust-base64) |
| `base64` | 0.23.1 | MIT OR Apache-2.0 | [github.com/marshallpierce/rust-base64](https://github.com/marshallpierce/rust-base64) |
| `bit_field` | 0.10.4 | MIT OR Apache-2.0 | [github.com/phil-opp/rust-bit-field](https://github.com/phil-opp/rust-bit-field) |
| `bitflags` | 1.3.2 | MIT/Apache-2.0 | [github.com/bitflags/bitflags](https://github.com/bitflags/bitflags) |
| `bitflags` | 2.13.2 | MIT OR Apache-2.0 | [github.com/bitflags/bitflags](https://github.com/bitflags/bitflags) |
| `block-buffer` | 0.10.4 | MIT OR Apache-2.0 | [github.com/RustCrypto/utils](https://github.com/RustCrypto/utils) |
| `blocking` | 1.7.0 | Apache-2.0 OR MIT | [github.com/smol-rs/blocking](https://github.com/smol-rs/blocking) |
| `bytemuck` | 1.25.2 | Zlib OR Apache-2.0 OR MIT | [github.com/Lokathor/bytemuck](https://github.com/Lokathor/bytemuck) |
| `byteorder` | 1.5.0 | Unlicense OR MIT | [github.com/BurntSushi/byteorder](https://github.com/BurntSushi/byteorder) |
| `byteorder-lite` | 0.1.0 | Unlicense OR MIT | [github.com/image-rs/byteorder-lite](https://github.com/image-rs/byteorder-lite) |
| `bytes` | 1.12.1 | MIT | [github.com/tokio-rs/bytes](https://github.com/tokio-rs/bytes) |
| `cfg-if` | 1.0.5 | MIT OR Apache-2.0 | [github.com/rust-lang/cfg-if](https://github.com/rust-lang/cfg-if) |
| `chrono` | 0.4.45 | MIT OR Apache-2.0 | [github.com/chronotope/chrono](https://github.com/chronotope/chrono) |
| `cipher` | 0.4.4 | MIT OR Apache-2.0 | [github.com/RustCrypto/traits](https://github.com/RustCrypto/traits) |
| `color_quant` | 1.1.0 | MIT | [github.com/image-rs/color_quant.git](https://github.com/image-rs/color_quant.git) |
| `concurrent-queue` | 2.5.0 | Apache-2.0 OR MIT | [github.com/smol-rs/concurrent-queue](https://github.com/smol-rs/concurrent-queue) |
| `convert_case` | 0.10.0 | MIT | [github.com/rutrum/convert-case](https://github.com/rutrum/convert-case) |
| `cookie` | 0.18.2 | MIT OR Apache-2.0 | [github.com/SergioBenitez/cookie-rs](https://github.com/SergioBenitez/cookie-rs) |
| `cookie_store` | 0.22.1 | MIT OR Apache-2.0 | [github.com/pfernie/cookie_store](https://github.com/pfernie/cookie_store) |
| `core_detect` | 1.0.0 | MIT/Apache-2.0 | [github.com/thomcc/core_detect](https://github.com/thomcc/core_detect) |
| `core_maths` | 0.1.1 | MIT | [github.com/robertbastian/core_maths](https://github.com/robertbastian/core_maths) |
| `cpufeatures` | 0.2.17 | MIT OR Apache-2.0 | [github.com/RustCrypto/utils](https://github.com/RustCrypto/utils) |
| `crc32fast` | 1.5.5 | MIT OR Apache-2.0 | [github.com/srijs/rust-crc32fast](https://github.com/srijs/rust-crc32fast) |
| `crossbeam-deque` | 0.8.8 | MIT OR Apache-2.0 | [github.com/crossbeam-rs/crossbeam](https://github.com/crossbeam-rs/crossbeam) |
| `crossbeam-epoch` | 0.9.21 | MIT OR Apache-2.0 | [github.com/crossbeam-rs/crossbeam](https://github.com/crossbeam-rs/crossbeam) |
| `crossbeam-utils` | 0.8.23 | MIT OR Apache-2.0 | [github.com/crossbeam-rs/crossbeam](https://github.com/crossbeam-rs/crossbeam) |
| `crypto-common` | 0.1.7 | MIT OR Apache-2.0 | [github.com/RustCrypto/traits](https://github.com/RustCrypto/traits) |
| `ctr` | 0.9.2 | MIT OR Apache-2.0 | [github.com/RustCrypto/block-modes](https://github.com/RustCrypto/block-modes) |
| `data-url` | 0.3.2 | MIT OR Apache-2.0 | [github.com/servo/rust-url](https://github.com/servo/rust-url) |
| `deranged` | 0.5.9 | MIT OR Apache-2.0 | [github.com/jhpratt/deranged](https://github.com/jhpratt/deranged) |
| `derive_more` | 2.1.1 | MIT | [github.com/JelteF/derive_more](https://github.com/JelteF/derive_more) |
| `derive_more-impl` | 2.1.1 | MIT | [github.com/JelteF/derive_more](https://github.com/JelteF/derive_more) |
| `digest` | 0.10.7 | MIT OR Apache-2.0 | [github.com/RustCrypto/traits](https://github.com/RustCrypto/traits) |
| `displaydoc` | 0.2.7 | MIT OR Apache-2.0 | [github.com/yaahc/displaydoc](https://github.com/yaahc/displaydoc) |
| `document-features` | 0.2.12 | MIT OR Apache-2.0 | [github.com/slint-ui/document-features](https://github.com/slint-ui/document-features) |
| `dunce` | 1.0.5 | CC0-1.0 OR MIT-0 OR Apache-2.0 | [gitlab.com/kornelski/dunce](https://gitlab.com/kornelski/dunce) |
| `dyn-clone` | 1.0.20 | MIT OR Apache-2.0 | [github.com/dtolnay/dyn-clone](https://github.com/dtolnay/dyn-clone) |
| `either` | 1.19.0 | MIT OR Apache-2.0 | [github.com/rayon-rs/either](https://github.com/rayon-rs/either) |
| `encoding_rs` | 0.8.44 | (Apache-2.0 OR MIT) AND BSD-3-Clause | [github.com/hsivonen/encoding_rs](https://github.com/hsivonen/encoding_rs) |
| `enumn` | 0.1.14 | MIT OR Apache-2.0 | [github.com/dtolnay/enumn](https://github.com/dtolnay/enumn) |
| `equivalent` | 1.0.3 | Apache-2.0 OR MIT | [github.com/indexmap-rs/equivalent](https://github.com/indexmap-rs/equivalent) |
| `errno` | 0.3.14 | MIT OR Apache-2.0 | [github.com/lambda-fairy/rust-errno](https://github.com/lambda-fairy/rust-errno) |
| `etagere` | 0.2.15 | MIT/Apache-2.0 | [github.com/nical/etagere](https://github.com/nical/etagere) |
| `euclid` | 0.22.14 | MIT OR Apache-2.0 | [github.com/servo/euclid](https://github.com/servo/euclid) |
| `event-listener` | 5.4.2 | Apache-2.0 OR MIT | [github.com/smol-rs/event-listener](https://github.com/smol-rs/event-listener) |
| `event-listener-strategy` | 0.5.4 | Apache-2.0 OR MIT | [github.com/smol-rs/event-listener-strategy](https://github.com/smol-rs/event-listener-strategy) |
| `exr` | 1.74.3 | BSD-3-Clause | [github.com/johannesvollmer/exrs](https://github.com/johannesvollmer/exrs) |
| `fastrand` | 2.5.0 | Apache-2.0 OR MIT | [github.com/smol-rs/fastrand](https://github.com/smol-rs/fastrand) |
| `fax` | 0.2.7 | MIT | [github.com/pdf-rs/fax](https://github.com/pdf-rs/fax) |
| `fdeflate` | 0.3.7 | MIT OR Apache-2.0 | [github.com/image-rs/fdeflate](https://github.com/image-rs/fdeflate) |
| `flate2` | 1.1.11 | MIT OR Apache-2.0 | [github.com/rust-lang/flate2-rs](https://github.com/rust-lang/flate2-rs) |
| `float-cmp` | 0.9.0 | MIT | [github.com/mikedilger/float-cmp](https://github.com/mikedilger/float-cmp) |
| `float_next_after` | 1.0.0 | MIT | [gitlab.com/bronsonbdevost/next_afterf](https://gitlab.com/bronsonbdevost/next_afterf) |
| `fluent-uri` | 0.1.4 | MIT | [github.com/yescallop/fluent-uri-rs](https://github.com/yescallop/fluent-uri-rs) |
| `flume` | 0.12.0 | Apache-2.0/MIT | [github.com/zesterer/flume](https://github.com/zesterer/flume) |
| `foldhash` | 0.2.0 | Zlib | [github.com/orlp/foldhash](https://github.com/orlp/foldhash) |
| `fontdb` | 0.23.0 | MIT | [github.com/RazrFalcon/fontdb](https://github.com/RazrFalcon/fontdb) |
| `form_urlencoded` | 1.2.2 | MIT OR Apache-2.0 | [github.com/servo/rust-url](https://github.com/servo/rust-url) |
| `futf` | 0.1.5 | MIT / Apache-2.0 | [github.com/servo/futf](https://github.com/servo/futf) |
| `futures` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-channel` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-core` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-executor` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-io` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-lite` | 2.6.1 | Apache-2.0 OR MIT | [github.com/smol-rs/futures-lite](https://github.com/smol-rs/futures-lite) |
| `futures-macro` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-sink` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-task` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `futures-util` | 0.3.34 | MIT OR Apache-2.0 | [github.com/rust-lang/futures-rs](https://github.com/rust-lang/futures-rs) |
| `generic-array` | 0.14.7 | MIT | [github.com/fizyk20/generic-array.git](https://github.com/fizyk20/generic-array.git) |
| `getrandom` | 0.2.17 | MIT OR Apache-2.0 | [github.com/rust-random/getrandom](https://github.com/rust-random/getrandom) |
| `getrandom` | 0.3.4 | MIT OR Apache-2.0 | [github.com/rust-random/getrandom](https://github.com/rust-random/getrandom) |
| `getrandom` | 0.4.3 | MIT OR Apache-2.0 | [github.com/rust-random/getrandom](https://github.com/rust-random/getrandom) |
| `ghash` | 0.5.1 | Apache-2.0 OR MIT | [github.com/RustCrypto/universal-hashes](https://github.com/RustCrypto/universal-hashes) |
| `gif` | 0.14.2 | MIT OR Apache-2.0 | [github.com/image-rs/image-gif](https://github.com/image-rs/image-gif) |
| `gpui-base` | 0.9.1 | Apache-2.0 | [github.com/longbridge/gpui-kit](https://github.com/longbridge/gpui-kit) |
| `gpui-kit` | 0.9.1 | Apache-2.0 | [github.com/longbridge/gpui-kit](https://github.com/longbridge/gpui-kit) |
| `gpui-pre` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-collections` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-derive-refineable` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-http-client` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-macros` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-platform` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-refineable` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-scheduler` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-shared-string` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-sum-tree` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-util` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-windows` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-ztracing` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `gpui-pre-ztracing-macro` | 0.3.12 | Apache-2.0 | [github.com/zed-industries/zed](https://github.com/zed-industries/zed) |
| `half` | 2.7.1 | MIT OR Apache-2.0 | [github.com/VoidStarKat/half-rs](https://github.com/VoidStarKat/half-rs) |
| `hash32` | 0.3.1 | MIT OR Apache-2.0 | [github.com/japaric/hash32](https://github.com/japaric/hash32) |
| `hashbrown` | 0.16.1 | MIT OR Apache-2.0 | [github.com/rust-lang/hashbrown](https://github.com/rust-lang/hashbrown) |
| `hashbrown` | 0.17.1 | MIT OR Apache-2.0 | [github.com/rust-lang/hashbrown](https://github.com/rust-lang/hashbrown) |
| `heapless` | 0.9.3 | MIT OR Apache-2.0 | [github.com/rust-embedded/heapless](https://github.com/rust-embedded/heapless) |
| `heck` | 0.5.0 | MIT OR Apache-2.0 | [github.com/withoutboats/heck](https://github.com/withoutboats/heck) |
| `html5ever` | 0.27.0 | MIT OR Apache-2.0 | [github.com/servo/html5ever](https://github.com/servo/html5ever) |
| `http` | 1.5.0 | MIT OR Apache-2.0 | [github.com/hyperium/http](https://github.com/hyperium/http) |
| `http-body` | 1.1.0 | MIT | [github.com/hyperium/http-body](https://github.com/hyperium/http-body) |
| `http-body-util` | 0.1.5 | MIT | [github.com/hyperium/http-body](https://github.com/hyperium/http-body) |
| `httparse` | 1.10.1 | MIT OR Apache-2.0 | [github.com/seanmonstar/httparse](https://github.com/seanmonstar/httparse) |
| `hyper` | 1.12.0 | MIT | [github.com/hyperium/hyper](https://github.com/hyperium/hyper) |
| `hyper-tls` | 0.6.0 | MIT/Apache-2.0 | [github.com/hyperium/hyper-tls](https://github.com/hyperium/hyper-tls) |
| `hyper-util` | 0.1.21 | MIT | [github.com/hyperium/hyper-util](https://github.com/hyperium/hyper-util) |
| `icu_collections` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_locale_core` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_locale_fallback` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_locale_fallback_data` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_normalizer` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_normalizer_data` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_properties` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_properties_data` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_provider` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_segmenter` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `icu_segmenter_data` | 2.4.0 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `idna` | 1.1.0 | MIT OR Apache-2.0 | [github.com/servo/rust-url/](https://github.com/servo/rust-url/) |
| `idna_adapter` | 1.2.2 | Apache-2.0 OR MIT | [github.com/hsivonen/idna_adapter](https://github.com/hsivonen/idna_adapter) |
| `image` | 0.25.10 | MIT OR Apache-2.0 | [github.com/image-rs/image](https://github.com/image-rs/image) |
| `image-webp` | 0.2.4 | MIT OR Apache-2.0 | [github.com/image-rs/image-webp](https://github.com/image-rs/image-webp) |
| `imagesize` | 0.14.0 | MIT | [github.com/Roughsketch/imagesize](https://github.com/Roughsketch/imagesize) |
| `indexmap` | 2.14.2 | Apache-2.0 OR MIT | [github.com/indexmap-rs/indexmap](https://github.com/indexmap-rs/indexmap) |
| `inout` | 0.1.4 | MIT OR Apache-2.0 | [github.com/RustCrypto/utils](https://github.com/RustCrypto/utils) |
| `instant` | 0.1.13 | BSD-3-Clause | [github.com/sebcrozet/instant](https://github.com/sebcrozet/instant) |
| `inventory` | 0.3.25 | MIT OR Apache-2.0 | [github.com/dtolnay/inventory](https://github.com/dtolnay/inventory) |
| `ipnet` | 2.12.2 | MIT OR Apache-2.0 | [github.com/krisprice/ipnet](https://github.com/krisprice/ipnet) |
| `itertools` | 0.13.0 | MIT OR Apache-2.0 | [github.com/rust-itertools/itertools](https://github.com/rust-itertools/itertools) |
| `itertools` | 0.14.0 | MIT OR Apache-2.0 | [github.com/rust-itertools/itertools](https://github.com/rust-itertools/itertools) |
| `itoa` | 1.0.19 | MIT OR Apache-2.0 | [github.com/dtolnay/itoa](https://github.com/dtolnay/itoa) |
| `kurbo` | 0.13.1 | Apache-2.0 OR MIT | [github.com/linebender/kurbo](https://github.com/linebender/kurbo) |
| `lebe` | 0.5.3 | BSD-3-Clause | [github.com/johannesvollmer/lebe](https://github.com/johannesvollmer/lebe) |
| `libc` | 0.2.191 | MIT OR Apache-2.0 | [github.com/rust-lang/libc](https://github.com/rust-lang/libc) |
| `libm` | 0.2.16 | MIT | [github.com/rust-lang/compiler-builtins](https://github.com/rust-lang/compiler-builtins) |
| `litemap` | 0.8.3 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `litrs` | 1.0.1 | MIT OR Apache-2.0 | [github.com/LukasKalbertodt/litrs](https://github.com/LukasKalbertodt/litrs) |
| `lock_api` | 0.4.14 | MIT OR Apache-2.0 | [github.com/Amanieu/parking_lot](https://github.com/Amanieu/parking_lot) |
| `log` | 0.4.35 | MIT OR Apache-2.0 | [github.com/rust-lang/log](https://github.com/rust-lang/log) |
| `lsp-types` | 0.97.0 | MIT | [github.com/gluon-lang/lsp-types](https://github.com/gluon-lang/lsp-types) |
| `lyon` | 1.0.19 | MIT OR Apache-2.0 | [github.com/nical/lyon](https://github.com/nical/lyon) |
| `lyon_algorithms` | 1.0.22 | MIT OR Apache-2.0 | [github.com/nical/lyon](https://github.com/nical/lyon) |
| `lyon_geom` | 1.0.20 | MIT OR Apache-2.0 | [github.com/nical/lyon](https://github.com/nical/lyon) |
| `lyon_path` | 1.0.19 | MIT OR Apache-2.0 | [github.com/nical/lyon](https://github.com/nical/lyon) |
| `lyon_tessellation` | 1.0.23 | MIT OR Apache-2.0 | [github.com/nical/lyon](https://github.com/nical/lyon) |
| `mac` | 0.1.1 | MIT/Apache-2.0 | [github.com/reem/rust-mac.git](https://github.com/reem/rust-mac.git) |
| `markdown` | 1.0.0 | MIT | [github.com/wooorm/markdown-rs](https://github.com/wooorm/markdown-rs) |
| `markup5ever` | 0.12.1 | MIT OR Apache-2.0 | [github.com/servo/html5ever](https://github.com/servo/html5ever) |
| `markup5ever_rcdom` | 0.3.0 | MIT OR Apache-2.0 | [github.com/servo/html5ever](https://github.com/servo/html5ever) |
| `memchr` | 2.8.3 | Unlicense OR MIT | [github.com/BurntSushi/memchr](https://github.com/BurntSushi/memchr) |
| `memmap2` | 0.9.12 | MIT OR Apache-2.0 | [github.com/RazrFalcon/memmap2-rs](https://github.com/RazrFalcon/memmap2-rs) |
| `miniz_oxide` | 0.8.9 | MIT OR Zlib OR Apache-2.0 | [github.com/Frommi/miniz_oxide/tree/master/miniz_oxide](https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide) |
| `miniz_oxide` | 0.9.1 | MIT OR Zlib OR Apache-2.0 | [github.com/Frommi/miniz_oxide/tree/master/miniz_oxide](https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide) |
| `mio` | 1.2.4 | MIT | [github.com/tokio-rs/mio](https://github.com/tokio-rs/mio) |
| `moxcms` | 0.8.1 | BSD-3-Clause OR Apache-2.0 | [github.com/awxkee/moxcms.git](https://github.com/awxkee/moxcms.git) |
| `multiversion` | 0.8.1 | MIT OR Apache-2.0 | [github.com/calebzulawski/multiversion](https://github.com/calebzulawski/multiversion) |
| `multiversion-macros` | 0.8.1 | MIT OR Apache-2.0 | [github.com/calebzulawski/multiversion](https://github.com/calebzulawski/multiversion) |
| `multiversion_no_op` | 1.0.0 | Apache-2.0 OR MIT | [github.com/hsivonen/multiversion_no_op](https://github.com/hsivonen/multiversion_no_op) |
| `native-tls` | 0.2.18 | MIT OR Apache-2.0 | [github.com/rust-native-tls/rust-native-tls](https://github.com/rust-native-tls/rust-native-tls) |
| `new_debug_unreachable` | 1.0.6 | MIT | [github.com/mbrubeck/rust-debug-unreachable](https://github.com/mbrubeck/rust-debug-unreachable) |
| `num-conv` | 0.2.2 | MIT OR Apache-2.0 | [github.com/jhpratt/num-conv](https://github.com/jhpratt/num-conv) |
| `num-traits` | 0.2.19 | MIT OR Apache-2.0 | [github.com/rust-num/num-traits](https://github.com/rust-num/num-traits) |
| `num_cpus` | 1.17.0 | MIT OR Apache-2.0 | [github.com/seanmonstar/num_cpus](https://github.com/seanmonstar/num_cpus) |
| `once_cell` | 1.21.4 | MIT OR Apache-2.0 | [github.com/matklad/once_cell](https://github.com/matklad/once_cell) |
| `opaque-debug` | 0.3.1 | MIT OR Apache-2.0 | [github.com/RustCrypto/utils](https://github.com/RustCrypto/utils) |
| `parking` | 2.2.1 | Apache-2.0 OR MIT | [github.com/smol-rs/parking](https://github.com/smol-rs/parking) |
| `parking_lot` | 0.12.5 | MIT OR Apache-2.0 | [github.com/Amanieu/parking_lot](https://github.com/Amanieu/parking_lot) |
| `parking_lot_core` | 0.9.12 | MIT OR Apache-2.0 | [github.com/Amanieu/parking_lot](https://github.com/Amanieu/parking_lot) |
| `percent-encoding` | 2.3.2 | MIT OR Apache-2.0 | [github.com/servo/rust-url/](https://github.com/servo/rust-url/) |
| `phf` | 0.11.3 | MIT | [github.com/rust-phf/rust-phf](https://github.com/rust-phf/rust-phf) |
| `phf_shared` | 0.11.3 | MIT | [github.com/rust-phf/rust-phf](https://github.com/rust-phf/rust-phf) |
| `pico-args` | 0.5.0 | MIT | [github.com/RazrFalcon/pico-args](https://github.com/RazrFalcon/pico-args) |
| `pin-project` | 1.1.13 | Apache-2.0 OR MIT | [github.com/taiki-e/pin-project](https://github.com/taiki-e/pin-project) |
| `pin-project-internal` | 1.1.13 | Apache-2.0 OR MIT | [github.com/taiki-e/pin-project](https://github.com/taiki-e/pin-project) |
| `pin-project-lite` | 0.2.17 | Apache-2.0 OR MIT | [github.com/taiki-e/pin-project-lite](https://github.com/taiki-e/pin-project-lite) |
| `piper` | 0.2.5 | MIT OR Apache-2.0 | [github.com/smol-rs/piper](https://github.com/smol-rs/piper) |
| `png` | 0.17.16 | MIT OR Apache-2.0 | [github.com/image-rs/image-png](https://github.com/image-rs/image-png) |
| `png` | 0.18.1 | MIT OR Apache-2.0 | [github.com/image-rs/image-png](https://github.com/image-rs/image-png) |
| `polling` | 3.11.0 | Apache-2.0 OR MIT | [github.com/smol-rs/polling](https://github.com/smol-rs/polling) |
| `pollster` | 0.4.0 | Apache-2.0/MIT | [github.com/zesterer/pollster](https://github.com/zesterer/pollster) |
| `polycool` | 0.4.0 | MIT OR Apache-2.0 | [github.com/linebender/kurbo](https://github.com/linebender/kurbo) |
| `polyval` | 0.6.2 | Apache-2.0 OR MIT | [github.com/RustCrypto/universal-hashes](https://github.com/RustCrypto/universal-hashes) |
| `potential_utf` | 0.1.6 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `powerfmt` | 0.2.1 | MIT OR Apache-2.0 | [github.com/jhpratt/powerfmt](https://github.com/jhpratt/powerfmt) |
| `ppv-lite86` | 0.2.21 | MIT OR Apache-2.0 | [github.com/cryptocorrosion/cryptocorrosion](https://github.com/cryptocorrosion/cryptocorrosion) |
| `precomputed-hash` | 0.1.1 | MIT | [github.com/emilio/precomputed-hash](https://github.com/emilio/precomputed-hash) |
| `proc-macro-crate` | 3.5.0 | MIT OR Apache-2.0 | [github.com/bkchr/proc-macro-crate](https://github.com/bkchr/proc-macro-crate) |
| `proc-macro2` | 1.0.107 | MIT OR Apache-2.0 | [github.com/dtolnay/proc-macro2](https://github.com/dtolnay/proc-macro2) |
| `profiling` | 1.0.18 | MIT OR Apache-2.0 | [github.com/aclysma/profiling](https://github.com/aclysma/profiling) |
| `profiling-procmacros` | 1.0.18 | MIT OR Apache-2.0 | [github.com/aclysma/profiling](https://github.com/aclysma/profiling) |
| `psl-types` | 2.0.11 | MIT/Apache-2.0 | [github.com/addr-rs/psl-types](https://github.com/addr-rs/psl-types) |
| `publicsuffix` | 2.3.0 | MIT/Apache-2.0 | [github.com/rushmorem/publicsuffix](https://github.com/rushmorem/publicsuffix) |
| `pxfm` | 0.1.30 | BSD-3-Clause OR Apache-2.0 | [github.com/awxkee/pxfm](https://github.com/awxkee/pxfm) |
| `qoi` | 0.4.1 | MIT/Apache-2.0 | [github.com/aldanor/qoi-rust](https://github.com/aldanor/qoi-rust) |
| `quick-error` | 2.0.1 | MIT/Apache-2.0 | [http://github.com/tailhook/quick-error](http://github.com/tailhook/quick-error) |
| `quote` | 1.0.47 | MIT OR Apache-2.0 | [github.com/dtolnay/quote](https://github.com/dtolnay/quote) |
| `rand` | 0.9.5 | MIT OR Apache-2.0 | [github.com/rust-random/rand](https://github.com/rust-random/rand) |
| `rand_chacha` | 0.9.0 | MIT OR Apache-2.0 | [github.com/rust-random/rand](https://github.com/rust-random/rand) |
| `rand_core` | 0.6.4 | MIT OR Apache-2.0 | [github.com/rust-random/rand](https://github.com/rust-random/rand) |
| `rand_core` | 0.9.5 | MIT OR Apache-2.0 | [github.com/rust-random/rand](https://github.com/rust-random/rand) |
| `raw-window-handle` | 0.6.2 | MIT OR Apache-2.0 OR Zlib | [github.com/rust-windowing/raw-window-handle](https://github.com/rust-windowing/raw-window-handle) |
| `rayon` | 1.12.0 | MIT OR Apache-2.0 | [github.com/rayon-rs/rayon](https://github.com/rayon-rs/rayon) |
| `rayon-core` | 1.13.0 | MIT OR Apache-2.0 | [github.com/rayon-rs/rayon](https://github.com/rayon-rs/rayon) |
| `ref-cast` | 1.0.27 | MIT OR Apache-2.0 | [github.com/dtolnay/ref-cast](https://github.com/dtolnay/ref-cast) |
| `ref-cast-impl` | 1.0.27 | MIT OR Apache-2.0 | [github.com/dtolnay/ref-cast](https://github.com/dtolnay/ref-cast) |
| `regex` | 1.13.1 | MIT OR Apache-2.0 | [github.com/rust-lang/regex](https://github.com/rust-lang/regex) |
| `regex-automata` | 0.4.18 | MIT OR Apache-2.0 | [github.com/rust-lang/regex](https://github.com/rust-lang/regex) |
| `regex-syntax` | 0.8.11 | MIT OR Apache-2.0 | [github.com/rust-lang/regex](https://github.com/rust-lang/regex) |
| `reqwest` | 0.13.5 | MIT OR Apache-2.0 | [github.com/seanmonstar/reqwest](https://github.com/seanmonstar/reqwest) |
| `reqwest_cookie_store` | 0.10.0 | MIT/Apache-2.0 | [github.com/pfernie/reqwest_cookie_store](https://github.com/pfernie/reqwest_cookie_store) |
| `resvg` | 0.46.0 | Apache-2.0 OR MIT | [github.com/linebender/resvg](https://github.com/linebender/resvg) |
| `rgb` | 0.8.53 | MIT | [github.com/kornelski/rust-rgb](https://github.com/kornelski/rust-rgb) |
| `ropey` | 2.0.0-beta.1 | MIT OR Apache-2.0 | [github.com/cessen/ropey](https://github.com/cessen/ropey) |
| `roxmltree` | 0.21.2 | MIT OR Apache-2.0 | [github.com/RazrFalcon/roxmltree](https://github.com/RazrFalcon/roxmltree) |
| `rustc-demangle` | 0.1.28 | MIT/Apache-2.0 | [github.com/rust-lang/rustc-demangle](https://github.com/rust-lang/rustc-demangle) |
| `rustc-hash` | 2.1.3 | Apache-2.0 OR MIT | [github.com/rust-lang/rustc-hash](https://github.com/rust-lang/rustc-hash) |
| `rustix` | 1.1.6 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | [github.com/bytecodealliance/rustix](https://github.com/bytecodealliance/rustix) |
| `rustls-pki-types` | 1.16.0 | MIT OR Apache-2.0 | [github.com/rustls/pki-types](https://github.com/rustls/pki-types) |
| `rustybuzz` | 0.20.1 | MIT | [github.com/harfbuzz/rustybuzz](https://github.com/harfbuzz/rustybuzz) |
| `ryu` | 1.0.23 | Apache-2.0 OR BSL-1.0 | [github.com/dtolnay/ryu](https://github.com/dtolnay/ryu) |
| `schannel` | 0.1.30 | MIT | [github.com/steffengy/schannel-rs](https://github.com/steffengy/schannel-rs) |
| `schemars` | 1.2.3 | MIT | [github.com/GREsau/schemars](https://github.com/GREsau/schemars) |
| `schemars_derive` | 1.2.3 | MIT | [github.com/GREsau/schemars](https://github.com/GREsau/schemars) |
| `scopeguard` | 1.2.0 | MIT OR Apache-2.0 | [github.com/bluss/scopeguard](https://github.com/bluss/scopeguard) |
| `seahash` | 4.1.0 | MIT | [gitlab.redox-os.org/redox-os/seahash](https://gitlab.redox-os.org/redox-os/seahash) |
| `serde` | 1.0.229 | MIT OR Apache-2.0 | [github.com/serde-rs/serde](https://github.com/serde-rs/serde) |
| `serde_core` | 1.0.229 | MIT OR Apache-2.0 | [github.com/serde-rs/serde](https://github.com/serde-rs/serde) |
| `serde_derive` | 1.0.229 | MIT OR Apache-2.0 | [github.com/serde-rs/serde](https://github.com/serde-rs/serde) |
| `serde_derive_internals` | 0.30.0 | MIT OR Apache-2.0 | [github.com/serde-rs/serde](https://github.com/serde-rs/serde) |
| `serde_json` | 1.0.154 | MIT OR Apache-2.0 | [github.com/serde-rs/json](https://github.com/serde-rs/json) |
| `serde_repr` | 0.1.21 | MIT OR Apache-2.0 | [github.com/dtolnay/serde-repr](https://github.com/dtolnay/serde-repr) |
| `serde_urlencoded` | 0.7.1 | MIT/Apache-2.0 | [github.com/nox/serde_urlencoded](https://github.com/nox/serde_urlencoded) |
| `sha1_smol` | 1.0.1 | BSD-3-Clause | [github.com/mitsuhiko/sha1-smol](https://github.com/mitsuhiko/sha1-smol) |
| `sha2` | 0.10.9 | MIT OR Apache-2.0 | [github.com/RustCrypto/hashes](https://github.com/RustCrypto/hashes) |
| `simd-adler32` | 0.3.10 | MIT | [github.com/mcountryman/simd-adler32](https://github.com/mcountryman/simd-adler32) |
| `simdutf8` | 0.1.5 | MIT OR Apache-2.0 | [github.com/rusticstuff/simdutf8](https://github.com/rusticstuff/simdutf8) |
| `simplecss` | 0.2.2 | Apache-2.0 OR MIT | [github.com/linebender/simplecss](https://github.com/linebender/simplecss) |
| `siphasher` | 1.0.4 | MIT OR Apache-2.0 | [github.com/jedisct1/rust-siphash](https://github.com/jedisct1/rust-siphash) |
| `slab` | 0.4.12 | MIT | [github.com/tokio-rs/slab](https://github.com/tokio-rs/slab) |
| `slotmap` | 1.1.1 | Zlib | [github.com/orlp/slotmap](https://github.com/orlp/slotmap) |
| `smallvec` | 1.16.5 | MIT OR Apache-2.0 | [github.com/servo/rust-smallvec](https://github.com/servo/rust-smallvec) |
| `smol` | 2.0.2 | Apache-2.0 OR MIT | [github.com/smol-rs/smol](https://github.com/smol-rs/smol) |
| `smol_str` | 0.3.7 | MIT OR Apache-2.0 | [github.com/rust-lang/rust-analyzer/tree/master/lib/smol_str](https://github.com/rust-lang/rust-analyzer/tree/master/lib/smol_str) |
| `socket2` | 0.6.5 | MIT OR Apache-2.0 | [github.com/rust-lang/socket2](https://github.com/rust-lang/socket2) |
| `spin` | 0.10.1 | MIT | [github.com/mvdnes/spin-rs.git](https://github.com/mvdnes/spin-rs.git) |
| `spin` | 0.9.9 | MIT | [github.com/mvdnes/spin-rs.git](https://github.com/mvdnes/spin-rs.git) |
| `stable_deref_trait` | 1.2.1 | MIT OR Apache-2.0 | [github.com/storyyeller/stable_deref_trait](https://github.com/storyyeller/stable_deref_trait) |
| `static_assertions` | 1.1.0 | MIT OR Apache-2.0 | [github.com/nvzqz/static-assertions-rs](https://github.com/nvzqz/static-assertions-rs) |
| `str_indices` | 0.4.4 | MIT OR Apache-2.0 | [github.com/cessen/str_indices](https://github.com/cessen/str_indices) |
| `strict-num` | 0.1.1 | MIT | [github.com/RazrFalcon/strict-num](https://github.com/RazrFalcon/strict-num) |
| `string_cache` | 0.8.9 | MIT OR Apache-2.0 | [github.com/servo/string-cache](https://github.com/servo/string-cache) |
| `strum` | 0.28.0 | MIT | [github.com/Peternator7/strum](https://github.com/Peternator7/strum) |
| `strum_macros` | 0.28.0 | MIT | [github.com/Peternator7/strum](https://github.com/Peternator7/strum) |
| `subtle` | 2.6.1 | BSD-3-Clause | [github.com/dalek-cryptography/subtle](https://github.com/dalek-cryptography/subtle) |
| `svg_fmt` | 0.4.5 | MIT/Apache-2.0 | [github.com/nical/rust_debug](https://github.com/nical/rust_debug) |
| `svgtypes` | 0.16.2 | Apache-2.0 OR MIT | [github.com/linebender/svgtypes](https://github.com/linebender/svgtypes) |
| `syn` | 2.0.119 | MIT OR Apache-2.0 | [github.com/dtolnay/syn](https://github.com/dtolnay/syn) |
| `syn` | 3.0.10 | MIT OR Apache-2.0 | [github.com/dtolnay/syn](https://github.com/dtolnay/syn) |
| `sync_wrapper` | 1.0.2 | Apache-2.0 | [github.com/Actyx/sync_wrapper](https://github.com/Actyx/sync_wrapper) |
| `synstructure` | 0.14.0 | MIT | [github.com/mystor/synstructure](https://github.com/mystor/synstructure) |
| `taffy` | 0.15.1 | MIT | [github.com/DioxusLabs/taffy](https://github.com/DioxusLabs/taffy) |
| `target-features` | 0.1.6 | MIT OR Apache-2.0 | [github.com/calebzulawski/target-features](https://github.com/calebzulawski/target-features) |
| `tendril` | 0.4.3 | MIT/Apache-2.0 | [github.com/servo/tendril](https://github.com/servo/tendril) |
| `thiserror` | 2.0.21 | MIT OR Apache-2.0 | [github.com/dtolnay/thiserror](https://github.com/dtolnay/thiserror) |
| `thiserror-impl` | 2.0.21 | MIT OR Apache-2.0 | [github.com/dtolnay/thiserror](https://github.com/dtolnay/thiserror) |
| `tiff` | 0.11.3 | MIT | [github.com/image-rs/image-tiff](https://github.com/image-rs/image-tiff) |
| `time` | 0.3.55 | MIT OR Apache-2.0 | [github.com/time-rs/time](https://github.com/time-rs/time) |
| `time-core` | 0.1.9 | MIT OR Apache-2.0 | [github.com/time-rs/time](https://github.com/time-rs/time) |
| `time-macros` | 0.2.32 | MIT OR Apache-2.0 | [github.com/time-rs/time](https://github.com/time-rs/time) |
| `tiny-skia` | 0.11.4 | BSD-3-Clause | [github.com/RazrFalcon/tiny-skia](https://github.com/RazrFalcon/tiny-skia) |
| `tiny-skia-path` | 0.11.4 | BSD-3-Clause | [github.com/RazrFalcon/tiny-skia/tree/master/path](https://github.com/RazrFalcon/tiny-skia/tree/master/path) |
| `tinystr` | 0.8.5 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `tinyvec` | 1.13.3 | Zlib OR Apache-2.0 OR MIT | [github.com/Lokathor/tinyvec](https://github.com/Lokathor/tinyvec) |
| `tokio` | 1.54.1 | MIT | [github.com/tokio-rs/tokio](https://github.com/tokio-rs/tokio) |
| `tokio-macros` | 2.7.2 | MIT | [github.com/tokio-rs/tokio](https://github.com/tokio-rs/tokio) |
| `tokio-native-tls` | 0.3.1 | MIT | [github.com/tokio-rs/tls](https://github.com/tokio-rs/tls) |
| `toml_datetime` | 1.1.3+spec-1.1.0 | MIT OR Apache-2.0 | [github.com/toml-rs/toml](https://github.com/toml-rs/toml) |
| `toml_edit` | 0.25.19+spec-1.1.0 | MIT OR Apache-2.0 | [github.com/toml-rs/toml](https://github.com/toml-rs/toml) |
| `toml_parser` | 1.1.5+spec-1.1.0 | MIT OR Apache-2.0 | [github.com/toml-rs/toml](https://github.com/toml-rs/toml) |
| `tower` | 0.5.3 | MIT | [github.com/tower-rs/tower](https://github.com/tower-rs/tower) |
| `tower-http` | 0.6.11 | MIT | [github.com/tower-rs/tower-http](https://github.com/tower-rs/tower-http) |
| `tower-layer` | 0.3.3 | MIT | [github.com/tower-rs/tower](https://github.com/tower-rs/tower) |
| `tower-service` | 0.3.3 | MIT | [github.com/tower-rs/tower](https://github.com/tower-rs/tower) |
| `tracing` | 0.1.44 | MIT | [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing) |
| `tracing-attributes` | 0.1.31 | MIT | [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing) |
| `tracing-core` | 0.1.36 | MIT | [github.com/tokio-rs/tracing](https://github.com/tokio-rs/tracing) |
| `try-lock` | 0.2.5 | MIT | [github.com/seanmonstar/try-lock](https://github.com/seanmonstar/try-lock) |
| `ttf-parser` | 0.25.1 | MIT OR Apache-2.0 | [github.com/harfbuzz/ttf-parser](https://github.com/harfbuzz/ttf-parser) |
| `typenum` | 1.20.1 | MIT OR Apache-2.0 | [github.com/paholg/typenum](https://github.com/paholg/typenum) |
| `unicode-bidi` | 0.3.18 | MIT OR Apache-2.0 | [github.com/servo/unicode-bidi](https://github.com/servo/unicode-bidi) |
| `unicode-bidi-mirroring` | 0.4.0 | MIT/Apache-2.0 | [github.com/RazrFalcon/unicode-bidi-mirroring](https://github.com/RazrFalcon/unicode-bidi-mirroring) |
| `unicode-ccc` | 0.4.0 | MIT/Apache-2.0 | [github.com/RazrFalcon/unicode-ccc](https://github.com/RazrFalcon/unicode-ccc) |
| `unicode-id` | 0.3.7 | MIT OR Apache-2.0 | [github.com/Boshen/unicode-id](https://github.com/Boshen/unicode-id) |
| `unicode-ident` | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | [github.com/dtolnay/unicode-ident](https://github.com/dtolnay/unicode-ident) |
| `unicode-linebreak` | 0.1.5 | Apache-2.0 | [github.com/axelf4/unicode-linebreak](https://github.com/axelf4/unicode-linebreak) |
| `unicode-properties` | 0.1.5 | (MIT OR Apache-2.0) AND Unicode-3.0 | [github.com/unicode-rs/unicode-properties](https://github.com/unicode-rs/unicode-properties) |
| `unicode-script` | 0.5.9 | MIT OR Apache-2.0 | [github.com/unicode-rs/unicode-script](https://github.com/unicode-rs/unicode-script) |
| `unicode-segmentation` | 1.13.3 | MIT OR Apache-2.0 | [github.com/unicode-rs/unicode-segmentation](https://github.com/unicode-rs/unicode-segmentation) |
| `unicode-vo` | 0.1.0 | MIT/Apache-2.0 | [github.com/RazrFalcon/unicode-vo](https://github.com/RazrFalcon/unicode-vo) |
| `universal-hash` | 0.5.1 | MIT OR Apache-2.0 | [github.com/RustCrypto/traits](https://github.com/RustCrypto/traits) |
| `url` | 2.5.8 | MIT OR Apache-2.0 | [github.com/servo/rust-url](https://github.com/servo/rust-url) |
| `usvg` | 0.46.0 | Apache-2.0 OR MIT | [github.com/linebender/resvg](https://github.com/linebender/resvg) |
| `utf-8` | 0.7.6 | MIT OR Apache-2.0 | [github.com/SimonSapin/rust-utf8](https://github.com/SimonSapin/rust-utf8) |
| `utf8_iter` | 1.1.0 | Apache-2.0 OR MIT | [github.com/hsivonen/utf8_iter](https://github.com/hsivonen/utf8_iter) |
| `utf_types` | 1.0.0 | Apache-2.0 OR MIT | [github.com/hsivonen/utf_types](https://github.com/hsivonen/utf_types) |
| `uuid` | 1.29.2 | Apache-2.0 OR MIT | [github.com/uuid-rs/uuid](https://github.com/uuid-rs/uuid) |
| `waker-fn` | 1.2.0 | Apache-2.0 OR MIT | [github.com/smol-rs/waker-fn](https://github.com/smol-rs/waker-fn) |
| `want` | 0.3.2 | MIT | [github.com/seanmonstar/want](https://github.com/seanmonstar/want) |
| `web-time` | 1.1.0 | MIT OR Apache-2.0 | [github.com/daxpedda/web-time](https://github.com/daxpedda/web-time) |
| `webview2-com` | 0.39.1 | MIT | [github.com/wravery/webview2-rs](https://github.com/wravery/webview2-rs) |
| `webview2-com-macros` | 0.8.1 | MIT | [github.com/wravery/webview2-rs](https://github.com/wravery/webview2-rs) |
| `webview2-com-sys` | 0.39.1 | MIT | [github.com/wravery/webview2-rs](https://github.com/wravery/webview2-rs) |
| `weezl` | 0.1.12 | MIT OR Apache-2.0 | [github.com/image-rs/weezl](https://github.com/image-rs/weezl) |
| `which` | 8.0.6 | MIT | [github.com/harryfei/which-rs.git](https://github.com/harryfei/which-rs.git) |
| `windows` | 0.58.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows` | 0.62.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-collections` | 0.3.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-core` | 0.58.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-core` | 0.62.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-future` | 0.3.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-implement` | 0.58.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-implement` | 0.60.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-interface` | 0.58.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-interface` | 0.59.3 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-link` | 0.2.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-numerics` | 0.3.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-registry` | 0.6.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-result` | 0.2.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-result` | 0.4.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-strings` | 0.1.0 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-strings` | 0.5.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-sys` | 0.61.2 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-targets` | 0.52.6 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows-threading` | 0.2.1 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `windows_x86_64_msvc` | 0.52.6 | MIT OR Apache-2.0 | [github.com/microsoft/windows-rs](https://github.com/microsoft/windows-rs) |
| `winnow` | 1.0.5 | MIT | [github.com/winnow-rs/winnow](https://github.com/winnow-rs/winnow) |
| `writeable` | 0.6.4 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `xml5ever` | 0.18.1 | MIT OR Apache-2.0 | [github.com/servo/html5ever](https://github.com/servo/html5ever) |
| `xmlwriter` | 0.1.0 | MIT | [github.com/RazrFalcon/xmlwriter](https://github.com/RazrFalcon/xmlwriter) |
| `yoke` | 0.8.4 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `yoke-derive` | 0.8.4 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zerocopy` | 0.8.63 | BSD-2-Clause OR Apache-2.0 OR MIT | [github.com/google/zerocopy](https://github.com/google/zerocopy) |
| `zerocopy-derive` | 0.8.63 | BSD-2-Clause OR Apache-2.0 OR MIT | [github.com/google/zerocopy](https://github.com/google/zerocopy) |
| `zerofrom` | 0.1.8 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zerofrom-derive` | 0.1.8 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zeroize` | 1.9.1 | Apache-2.0 OR MIT | [github.com/RustCrypto/utils](https://github.com/RustCrypto/utils) |
| `zerotrie` | 0.2.5 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zerovec` | 0.11.9 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zerovec-derive` | 0.11.7 | Unicode-3.0 | [github.com/unicode-org/icu4x](https://github.com/unicode-org/icu4x) |
| `zmij` | 1.0.23 | MIT | [github.com/dtolnay/zmij](https://github.com/dtolnay/zmij) |
| `zune-core` | 0.5.3 | MIT OR Apache-2.0 OR Zlib | [github.com/etemesi254/zune-image](https://github.com/etemesi254/zune-image) |
| `zune-inflate` | 0.2.54 | MIT OR Apache-2.0 OR Zlib | [github.com/etemesi254/zune-image/tree/main/zune-inflate](https://github.com/etemesi254/zune-image/tree/main/zune-inflate) |
| `zune-jpeg` | 0.5.15 | MIT OR Apache-2.0 OR Zlib | [github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg](https://github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg) |

---

마지막 갱신: 2026-11-28. 실행 파일에 실리는 라이브러리가 바뀌면 이 문서와 `licenses/THIRD-PARTY-NOTICES.txt` 를 함께 다시 만듭니다.
