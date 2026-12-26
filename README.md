# MusicBrainz snapshot for Kalinka Player

A reduced copy of the [MusicBrainz](https://musicbrainz.org/) database in one SQLite file. [Kalinka Player](https://github.com/Kalinka-Player/KalinkaPlayer) can match your music files against it on the streamer itself, instead of asking the MusicBrainz web service for each one.

You don't need to download anything from here by hand: Kalinka Player versions that support a local copy fetch it themselves.

## What it holds

- **Artists:** names, sort names, aliases and area.
- **Albums and their releases:** titles, credited artists, status, language, date and country.
- **Tracklists:** titles, positions, lengths, recording artists and recording ids.
- **Genres:** each album's, ordered by the votes that it and its releases have on MusicBrainz.
- **Cover flag:** whether a release has a front cover in the [Cover Art Archive](https://coverartarchive.org/). The covers themselves are not included.
- **Search indexes** over album titles, artist names and aliases.

Other tags, ratings, relationships, labels and barcodes are left out, and so are recordings that are on no release.

## Files

Each [release](https://github.com/Kalinka-Player/musicbrainz-snapshot/releases) is one snapshot, named after the date of the MusicBrainz dump it was made from. The one marked **Latest** is the current one.

- `manifest-v1.json` lists the parts in order, with their addresses and checksums, and the size and checksum of the whole file. `v1` is the version of the database layout.
- `musicbrainz-NNN.zst` are the parts. Each holds up to 64 MiB of the file, compressed by itself with Zstandard.

The current manifest is always at:

```
https://github.com/Kalinka-Player/musicbrainz-snapshot/releases/latest/download/manifest-v1.json
```

To put the file together by hand, download all parts of one release into an empty folder and run:

```bash
cat musicbrainz-*.zst | zstd -d -o musicbrainz.db
sha256sum musicbrainz.db   # compare with "sha256" in the manifest
```

## Licence and credit

The data comes from [MusicBrainz](https://musicbrainz.org/), whose community collects and maintains it.

The snapshots and this repository are under the [Creative Commons Attribution-NonCommercial-ShareAlike 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) licence ([full text](LICENSE)). You may use and share them for non-commercial purposes if you credit MusicBrainz and pass on what you make from them under the same licence.

That is the licence of the genres and the cover flag. Everything else is MusicBrainz's core data, which is [CC0](https://musicbrainz.org/doc/About/Data_License), and you can get it without conditions from the [original dumps](https://musicbrainz.org/doc/MusicBrainz_Database/Download). For commercial use, see [MetaBrainz's options](https://metabrainz.org/supporters/account-type).

What was changed: the dumps were reduced to the data listed above and put into another file format. This is not an official MusicBrainz download and is not affiliated with the MetaBrainz Foundation. Corrections to the data belong in [MusicBrainz](https://musicbrainz.org/), and reach a later snapshot from there.
