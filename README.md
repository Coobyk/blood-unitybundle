# blood-unitybundle

A pure [Blood](https://blood-lang.org) reader for Unity asset bundles
(`UnityFS`) and serialized files, the Blood-native replacement for UnityPy.

## What is here

- `lz4.blood` — LZ4 block decompressor (literals + overlapping matches).
- `unityfs.blood` — UnityFS header, blocks-info decompression, block table,
  directory entries and `read_payload` (concatenated serialized files).
- `serialized.blood` — serialized-file header, type table (with or without a
  TypeTree), object table and external references.
- `typetree_read.blood` — generic TypeTree value reader (scalars, strings,
  arrays, nested structs, alignment).
- `common_strings.blood` — Unity's shared-string table for high-bit offsets.
- `assets.blood` — `TextAsset` reader (TypeTree and raw paths).
- `texture.blood` — `Texture2D` info + image decoders (RGBA32, RGB24, DXT1,
  DXT5).
- `audio.blood` — `AudioClip` info + PCM→WAV encoding.
- `scene_extract.blood` — scene extraction: GameObject names, full Transform
  world matrices (position + Z rotation + scale up the parent chain),
  2D colliders (box/circle/polygon/edge), spawns, enemies and
  MonoBehaviour → MonoScript class-name resolution.
- `scene_cli.blood` — `extract-scenes` command line: writes
  `assets/scenes/<name>.json` for scene bundles.

## Usage

Add this directory as a Blood package and call:

```blood
let bytes = std.sys.Fs.read("some.bundle")?
let payload = unitybundle.read_payload(bytes.view_of())?
let header = unitybundle.parse_header(payload.view_of())
```

Scene extraction:

```sh
blood build unitybundle.main -o extract-scenes
extract-scenes --root /path/to/Silksong abyss_01
```

## Tests

`*_tests.blood` cover LZ4, the UnityFS header, serialized-file parsing,
TypeTree reads and (when the game files are present) a real scene
round-trip. Run with `blood test .`.
