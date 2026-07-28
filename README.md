> **This is a mirror, kept alive so [MLM](https://github.com/CampingAvocado/MLM) can build.**
>
> The commit MLM pins is `9d8ff9304cc7419c6b6b6274daca653b629f0ace`, on the `mlm-pin`
> branch. It is one commit on top of upstream v0.11.1, "Calculate correct info_hash for
> torrents with empty directory names".

### Where the original went

MLM used to depend on `StirlingMouse/lava_torrent`. In July 2026 MyAnonaMouse blocked the MLM
client site-wide over a bug in how it built torrent download links. Not long after, the
author's GitHub account was gone, and this dependency with it. MLM stopped building for
everyone, because Cargo could no longer resolve the URL in its Cargo.toml.

The commit itself was still reachable through the upstream fork network, so this repo is
that commit, re-hosted so the build works again.

### What this repo is not

It is a mirror, not a maintained fork. Nothing here is modified and nothing new is
planned. For real development, issues or releases, go upstream to
[ttlajus/lava_torrent](https://github.com/ttlajus/lava_torrent).

---

# lava_torrent

[![crates.io](https://img.shields.io/crates/v/lava_torrent.svg)](https://crates.io/crates/lava_torrent)
[![Build Status](https://github.com/ttlajus/lava_torrent/actions/workflows/rust.yml/badge.svg)](https://github.com/ttlajus/lava_torrent/actions/workflows/rust.yml)
[![codecov](https://codecov.io/gh/ttlajus/lava_torrent/branch/master/graph/badge.svg)](https://codecov.io/gh/ttlajus/lava_torrent)

`lava_torrent` is a library for parsing/encoding/creating bencode and *.torrent* files.

**NOTE: `lava_torrent` is now in maintenance mode.**
Bugs will still be fixed, but no new features will be released.
If you need something, feel free to fork.

## *Quick Start*
Read a torrent ([v1]) and print it and its info hash.

```rust
use lava_torrent::torrent::v1::Torrent;

let torrent = Torrent::read_from_file("sample.torrent").unwrap();
println!("{}", torrent);
println!("Info hash: {}", torrent.info_hash());
```

Create a torrent ([v1]) from files in a directory and save the *.torrent* file.

```rust
use lava_torrent::torrent::v1::TorrentBuilder;

let torrent = TorrentBuilder::new("dir/", 1048576).build().unwrap();
torrent.write_into_file("sample.torrent").unwrap();
```

Bencode (de)serialization.

```rust
use lava_torrent::bencode::BencodeElem;

let bytes = "d4:spam4:eggse".as_bytes();
let dict = BencodeElem::Dictionary([("spam".to_owned(), "eggs".into())].into());

assert_eq!(BencodeElem::from_bytes(bytes).unwrap()[0], dict);
assert_eq!(dict.encode(), bytes);

assert!(dict.write_into_file("/tmp/foo").is_ok());
assert_eq!(BencodeElem::from_file("/tmp/foo").unwrap()[0], dict);
```

## *More Info*
Please check the [documentation].

[v1]: http://bittorrent.org/beps/bep_0003.html
[documentation]: https://docs.rs/lava_torrent/

License: MIT OR Apache-2.0
