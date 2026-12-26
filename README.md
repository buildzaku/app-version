# app-version

Release versioning for [Zaku](https://github.com/buildzaku/zaku).

## CLI

```sh
app-version show 27.1-beta.2 --branch   # 27.1.x
app-version bump 27.1-beta.2 beta       # 27.1-beta.3
app-version promote 27.1-beta.3 stable  # 27.1
app-version latest stable               # 27.1
```

## Library

```rust
use app_version::{AppVersion, ReleaseChannel};

let version = "27.1-beta.2".parse::<AppVersion>()?;

assert_eq!(version.release_channel()?, ReleaseChannel::Beta);
assert_eq!(version.release_branch(), "27.1.x");
```

#### License

<sup>
Licensed under either of <a href="LICENSE-APACHE">Apache License, Version 2.0</a> or <a href="LICENSE-MIT">MIT license</a> at your option.
</sup>
<br>
<sup>
Any contribution intentionally submitted for inclusion in this repository by you shall be dual-licensed as above, without any additional terms or conditions.
</sup>
