# kim-musica-features

MCP server providing audio features data (BPM, key, energy, danceability)
for music tracks. Designed to complement Spotify integrations that lack
audio features post-February 2026 API migration.

## Status

Early development. Not ready for general use.

## Data sources

This project uses [GetSongBPM](https://getsongbpm.com/) as primary source
for tempo, key, and audio features data. Thanks to GetSongBPM for providing
free API access for personal projects.

Additional sources under evaluation:
- [MusicBrainz](https://musicbrainz.org/) — open music encyclopedia for ISRC/MBID resolution
- [AcousticBrainz](https://acousticbrainz.org/) — archived acoustic analysis database

## License

To be defined.
