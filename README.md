# blood-base58

Base58 and Base58Check in pure Blood — the encoding Bitcoin and its derivatives use for legacy
addresses and WIF keys.

Blood's `std.enc` ships hex, base32 and base64, and `std.crypto` ships SHA-256, but there is no
Base58 anywhere in the standard library or the first-party catalog. Every UTXO chain's legacy
address path needs it, so this package provides it with no `needs` and no `ffi`.

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_base58@v0.1.0
```

## API

```blood
blood_base58.encode(bytes: [u8]) -> str
blood_base58.decode(s: str) -> Vec<u8> fails { Error }
blood_base58.encode_check(payload: [u8]) -> str          // appends 4-byte SHA-256d checksum
blood_base58.decode_check(s: str) -> Vec<u8> fails { Error }
blood_base58.checksum(payload: [u8]) -> [u8; 4]
blood_base58.digit_value(b: u8) -> Option<u8>
blood_base58.leading_zero_bytes(bytes: [u8]) -> u64

pub const ALPHABET: str          // the Bitcoin alphabet, no 0/O/I/l
pub const CHECKSUM_LEN: u64      // 4
pub enum Error { InvalidChar { at: u64, byte: u8 }, BadChecksum, TooShort { len: u64 } }
```

`decode` reports the exact offset of a character outside the alphabet, so callers can say where
the address went wrong instead of just "invalid".

## Tests

```sh
blood test    # 7 passed, 0 failed
blood check   # ok
blood lint    # 0 findings
```

- 21 vectors from Bitcoin Core's `src/test/data/base58_encode_decode.json`, fetched unmodified and
  checked in both directions (encode and decode).
- Base58Check anchored on the Bitcoin genesis address `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` and on
  the compressed WIF for private key 1, `KwDiBf89QgGbjEhKnhXJuH7LrciVrZi3qYjgd9M7rFU73sVHnoWn`.
- Rejection cases: a changed final character must fail `.BadChecksum`; `0OIl` must fail with the
  right offset; input shorter than a checksum must fail `.TooShort`; leading zero bytes must
  survive as leading `1`s.

## Limits

- Pre-alpha, unaudited, not for production. No constant-time claims: this encodes and decodes
  public address data, not secrets.
- Only the Bitcoin alphabet and the SHA-256d checksum are implemented. Chains with a different
  alphabet (e.g. Ripple) or a different checksum are out of scope.
- `decode` accepts any length; it does not enforce a maximum address size.

## Related

- [blood-ripemd160](https://github.com/SamiAhmed7777/blood_ripemd160) — `hash160` for P2PKH payloads
- [blood-spv](https://github.com/SamiAhmed7777/blood_spv) — header and merkle proof verification

MIT licensed.
