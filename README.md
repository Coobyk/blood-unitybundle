# blood-unitybundle

A pure [Blood](https://blood-lang.org) reader for Unity asset bundles
(`UnityFS`), the first piece of a Blood-native replacement for UnityPy.

## What is here

- `lz4.blood` — LZ4 block decompressor (literals + overlapping matches).
- `unityfs.blood` — UnityFS header parser, blocks-info decompression, block
  table and `read_payload` (concatenated uncompressed serialized files).
- `*_tests.blood` — LZ4, header and (when the game files are present) a real
  bundle round-trip through `read_payload`.

## Usage

Add this directory as a Blood package and call:

```blood
let bytes = std.sys.Fs.read("some.bundle")?
let payload = unitybundle.read_payload(bytes.view_of())
```

## Status

Header + block layer only so far. Next: `SerializedFile` (metadata, type
trees, object table), then the UnityPy-type extractors (scene, texture, audio,
text) on top of it.
