This is a modified fork of [Folio 2025](https://github.com/brunosimon/folio-2025) by Bruno Simon, under the MIT licence (see `license.md`).

What we changed:

- Nunito and Amatic SC are served from `static/fonts/` (with their OFL licences) instead of Google Fonts.
- Removed Google Analytics.
- Added `.env.production` with the build settings (compressed assets, music, whispers count), without a server address. Online features are off.
- Removed the `og:url` link to the original site, and made the preview image links relative.
- The build includes `license.md`.

Build with `npm run build && rm -f dist/sounds/musics/*.wav`. The game plays the mp3 versions of the music.
