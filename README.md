# reelweave-encode

[日本語](README.ja.md)

Encoding. It chooses settings that suit the destination and the video, and converts it into the video to publish.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** a wrapper of FFmpeg
- **Use on its own:** to convert a video that you have for the place where it is published.

## Data passed on

- **Takes:** the video, the destination, and limits of size and time
- **Gives:** the video to publish, the chosen settings, and the measured values

## Required (rough draft)

1. Write a format that suits the destination.
2. Measure quality, size, and time taken, so that settings can be compared.
3. Never damage a video that was made before, also when it stops halfway.

## Not in scope

- Making a new method of compression.
- Uploading videos.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The measure of quality, and the value to pass | The research "Criteria for layout and encoding" |
| Whether a difference is left after the site converts it again | Measure it ourselves and decide |

## Rules for a wrapper

The original tool: FFmpeg

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here. This has not been checked yet.

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
