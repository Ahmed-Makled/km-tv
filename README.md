<div align="center">
  <a href="https://km-tv.pages.dev/">
    <img src="https://km-tv.pages.dev/images/km-tv-logo-full.png" alt="KM TV" width="420">
  </a>

  <h1>KM TV</h1>
  <p>A remote-first player for your own playlists and media sources.</p>

  <p>
    <a href="https://km-tv.pages.dev/">Website</a> ·
    <a href="https://km-tv.pages.dev/install/">Installation guide</a> ·
    <a href="https://apps2samsung.com/">Apps2Samsung</a>
  </p>
</div>

KM TV is a player for Samsung Tizen TVs. It does not include channels,
playlists, movies, subscriptions or other media. Add a source that you are
authorized to access, then use KM TV with the TV remote.

## Installation

The official website has the current Samsung package and the complete setup
guide: [km-tv.pages.dev](https://km-tv.pages.dev/).

KM TV is listed in the [Apps2Samsung community catalog](https://github.com/Apps2Samsung/tizen-community-packages).
Apps2Samsung may re-sign the WGT as required for installation; this does not
grant permission to remove KM TV attribution, branding or update mechanisms.
The first installation may require Samsung account sign-in so Apps2Samsung can
create a certificate for the TV.

## Features

- Live TV, movies and series views
- M3U playlists and Xtream Codes sources
- Guide and favourites
- Subtitles and audio-track controls
- QR-based phone pairing
- Optional account sign-in

## Updates

The TV updater reads a version manifest and release artifacts from this public,
read-only Supabase Storage bucket:

`https://vbcaiykerynisdgehdho.supabase.co/storage/v1/object/public/kmtv-updates/`

This URL is an update delivery endpoint, not the KM TV website and not a media
or channel source. It is public so TVs can check for updates without requiring
a user login. The private repository and service-role credentials are not
stored there.

## Repository

This public repository contains the catalog-facing project information for KM
TV. Visit the [KM TV website](https://km-tv.pages.dev/) for downloads,
installation instructions and the phone pairing page.

## Redistribution

The KM TV application may be redistributed through Apps2Samsung and other
community catalogs. Please do not add copyrighted channels, provider
credentials or customer playlist data to this repository.
