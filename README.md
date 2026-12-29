# reelweave-encode

[日本語](README.ja.md)

Encoding. It chooses settings that suit the destination and the video, and converts it into the video to publish.

> This is a rough draft of the requirements, which the owner agreed to on 2026-12-30 ([D-2](docs/decisions/D-2.md), in Japanese). There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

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
| YouTube or YouTube Shorts | Look at the sample made by hand |
| The measure of quality, and the value to pass | The research "Criteria for layout and encoding" |
| Whether a difference is left after the site converts it again | Measure it ourselves and decide |

## Official settings of the places to publish

For now, we assume YouTube or YouTube Shorts. The other places are listed for comparison. The table shows what the official pages recommend for a normal video (not HDR), checked on 2026-12-30.

| Place | Video | Bitrate for 1080p | Sound | Source |
|---|---|---|---|---|
| YouTube | MP4, H.264 High Profile, same frame rate as the recording | 8 Mbps, or 12 Mbps at 48 to 60 fps | AAC-LC and others, 48 kHz, 384 kbps in stereo | [Recommended settings](https://support.google.com/youtube/answer/1722171) |
| YouTube Shorts | Square or vertical, up to 3 minutes | None of its own on this page | None of its own on this page | [About Shorts](https://support.google.com/youtube/answer/15424877) |
| Niconico | MP4, H.264 High Profile, constant frame rate up to 60 fps, up to 6 GB | 12 Mbps or more | AAC-LC, 48 kHz, 192 kbps in stereo | [Requirements](https://qa.nicovideo.jp/faq/show/5685), [detailed settings](https://qa.nicovideo.jp/faq/show/21908) (both in Japanese) |
| TikTok, Instagram, X | Not checked | Not checked | Not checked | None. The sites refuse automatic access, so a person has to look at them in a browser |

- A Short longer than 1 minute is blocked on all of YouTube when it has an active copyright claim. This matters for a video of 60 to 90 seconds with the music of a game.
- Niconico always converts the video again.

## To check with the sample made by hand

- Vertical or horizontal, and the length. For Shorts, whether it stays under 1 minute.
- The frame rate of the recording, and whether it is constant.
- Whether the fast arrows and feet still look clear at the recommended bitrate.
- Whether the sound keeps its quality, and whether its volume fits.
- The size of the file and the time taken, with at least two encoders.
- Which build of FFmpeg was used, and its license.

What the site does to the video after the upload can be seen only when the user uploads one. Until then, it stays open.

## Rules for a wrapper

The original tool: FFmpeg

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here: [License of FFmpeg](#license-of-ffmpeg).

## License of FFmpeg

Checked on 2026-12-30, in [LICENSE.md](https://github.com/FFmpeg/FFmpeg/blob/6c81307cf5d38f02b993b0ad81feb9fe000c9060/LICENSE.md) and [configure](https://github.com/FFmpeg/FFmpeg/blob/6c81307cf5d38f02b993b0ad81feb9fe000c9060/configure) of FFmpeg, and in its [legal page](https://ffmpeg.org/legal.html). This is what we read there, and not legal advice.

- FFmpeg is under the LGPL, version 2.1 or later. A build with `--enable-gpl` is under the GPL, version 2 or later. A build with `--enable-nonfree` must not be passed on to others.
- The conditions of the license apply when FFmpeg is copied, changed, or passed on. [The GPL](https://github.com/FFmpeg/FFmpeg/blob/6c81307cf5d38f02b993b0ad81feb9fe000c9060/COPYING.GPLv2) and [the LGPL](https://github.com/FFmpeg/FFmpeg/blob/6c81307cf5d38f02b993b0ad81feb9fe000c9060/COPYING.LGPLv2.1) do not restrict running it, and cover a video that it wrote only if the video itself contains a part of the program.
- So each user installs FFmpeg, and this repository does not contain it. If we ever pass FFmpeg on, check the conditions again first, such as giving the source code of the same build.
- FFmpeg gives out source code only. The builds for Windows that its [download page](https://ffmpeg.org/download.html) links to are made by others, and the license differs by build. [One of them](https://github.com/BtbN/FFmpeg-Builds) offers `gpl`, `lgpl`, and `nonfree`.

The encoder decides which build is needed:

| Encoder | Format | Build of FFmpeg | License of the build |
|---|---|---|---|
| libx264, libx265 | H.264, H.265 | `--enable-gpl` and the option of the library | GPL |
| NVENC, AMF, oneVPL (encoders in the hardware of NVIDIA, AMD, and Intel) | Depends on the hardware | Needs neither `--enable-gpl` nor `--enable-nonfree` | Stays LGPL |
| libopenh264, libsvtav1, libvpx | H.264, AV1, VP8 and VP9 | Only the option of the library | Stays LGPL |
| The AAC encoder of FFmpeg itself | AAC | No option | Stays LGPL |
| libfdk_aac | AAC | `--enable-nonfree` when it is combined with the GPL | Must not be passed on |

Not settled by reading:

- **Patents:** they are separate from the license. FFmpeg says that it does not know whether it uses patented methods, and that the law differs by country. It sees very little reason to worry in private use, and reports that owners of patents have asked for fees from commercial products.
- **Terms of the hardware encoders:** the terms of the drivers of NVIDIA, AMD, and Intel have not been read. Read them when one of these encoders is chosen.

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
