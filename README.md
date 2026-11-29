# Kot na Lune · Кот на Луне

Official website of the Russian-language rock band Kot na Lune from Dresden. Visitors can find concert announcements and past performances, listen to the album *The Первый*, read original lyrics alongside German translations, and contact the band for bookings.

**Official website** · [kotnalune.band](https://kotnalune.band)

## Technology

The site consists of five static HTML5 pages served directly from the repository root. It uses responsive CSS, local images and icons, and vanilla JavaScript for the mobile menu and the opt-in Spotify player. The lyrics expand using native HTML `<details>` and `<summary>` elements. The files are ready to serve without a build step or package installation.

## Pages and languages

| File | Language | Purpose |
| --- | --- | --- |
| [index.html](index.html) | German | Default homepage, served at `/`. Includes the band introduction, concerts, music, performance history, and booking contacts. |
| [index_ru.html](index_ru.html) | Russian | Russian homepage with the same sections and navigation order. |
| [songtexte.html](songtexte.html) | Bilingual | Shared lyrics page with original text and German translations. Both homepages link here. Its RU and DE links lead back to the respective homepages. |
| [privacy_de.html](privacy_de.html) | German | Privacy information, including the Spotify notice at `#spotify`. |
| [privacy.html](privacy.html) | Russian | Russian privacy information with the same `#spotify` anchor. |

The two homepages are maintained separately. Keep their section IDs (`about`, `concert`, `music`, `history`, and `contact`) in sync so menu links continue to work. The language switch on each privacy page opens the corresponding privacy page.

## Supporting files

| Files | Purpose |
| --- | --- |
| [styles.css](styles.css) | Shared layout, typography, mobile navigation, concert and music cards, and reduced-motion styles. The lyrics page also contains styles for its song list. |
| [spotify-consent.js](spotify-consent.js) | Loads and removes the Spotify player on both homepages. |
| `hero-logo.webp`, `hero-logo.png` | The WebP is displayed on the homepages and reused by the CSS light effect. The PNG is the band logo referenced in structured data. |
| `og-band.jpg` | Shared 1200 × 630 image for social previews. |
| `favicon.ico`, `favicon-96.png`, `apple-touch-icon.png` | Browser and Apple touch icons. |
| `instagram.svg`, `youtube.svg`, `tiktok.svg` | Social profile icons. The music platform icons are inline SVGs in the two homepages. |
| [robots.txt](robots.txt), [sitemap.xml](sitemap.xml) | Crawler instructions and the list of canonical public pages. |
| `README.md`, `.gitignore` | Project documentation and the Git exclusion for local WebStorm settings. |

## Updating concerts

1. Edit `#concert` in both homepages. Feature the nearest confirmed performance and keep its date, venue, and city consistent across languages. Concerts are maintained by hand.
2. After the show, add it once to `#history .history-list` on both pages, in reverse chronological order. Follow the existing date, event, venue, and city format.

   ```html
   <li><strong>26.11.2026</strong> — Paradiesnacht · ehs · Dresden</li>
   ```

3. Replace the announcement with the next confirmed show. When none is scheduled, use the existing message inside `.concert-info`.

   | German | Russian |
   | --- | --- |
   | Neue Konzerttermine werden in Kürze bekannt gegeben | Новые даты выступлений будут объявлены позже |

## Updating lyrics

Edit [songtexte.html](songtexte.html) once for both audiences. Each song has a `<details class="song">` block with a unique ID such as `song-1`. Its summary contains the display number and both titles. When adding a song, copy an existing block, assign a new ID, and set its display number.

Keep each German translation directly below the corresponding original line in `<span lang="de" class="translation">`. Preserve verse breaks and the language attributes of the original text. If the song count changes, update the count in the page description and social preview descriptions.

## SEO and link previews

- Use **Kot na Lune** and **Кот на Луне** in metadata. Give each page its own localized title and description. Match the document language to its primary language.
- Use absolute HTTPS canonical URLs on `kotnalune.band`. The German homepage uses `https://kotnalune.band/`. Keep reciprocal `de` and `ru` hreflang links on the homepage pair and the privacy-page pair. The homepages also use the German root as `x-default`. The shared lyrics page has one canonical URL.
- Keep Open Graph and Twitter Card titles and descriptions aligned with the page. Use its canonical address for `og:url`, its language for `og:locale`, and the absolute URL of `og-band.jpg` for both preview images. The current card type is `summary_large_image`.
- Both homepages describe the same `MusicGroup` in JSON-LD, with the identifier `https://kotnalune.band/#band` and a nested `MusicAlbum`. When band or album metadata changes, update both copies.
- Keep [sitemap.xml](sitemap.xml) in sync with public page URLs. [robots.txt](robots.txt) allows crawling and points to that sitemap.

## Spotify consent

On first load, the music section shows a localized notice and direct links to Spotify, Amazon Music, Apple Music, and YouTube Music. Selecting the enable button creates the Spotify album iframe. Selecting the disable button removes it and returns focus to the enable button. Reloading the page requires consent again. The four ordinary links work independently of the embedded player.

If the featured album changes, check the embed URL in `spotify-consent.js`, the direct platform links, the localized player titles, and the album metadata in both homepages.

## Local preview

From the repository root, use Python 3 to serve the files on your own machine.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/) and use the RU/DE switch. Check the menu at a narrow viewport, expand a song, and follow the privacy link from the Spotify notice. In the browser’s Network panel, reload a homepage and filter for `open.spotify.com`. The embed request should appear only after you enable the player. Disable it and confirm that the iframe disappears. Stop the local server with `Ctrl+C`.

## Manual publication

1. Review the release with `git status --short` and `git diff HEAD`. Preview the changed pages locally.
2. Connect with your usual server file-transfer client (for example, SFTP). Open the existing document root for `kotnalune.band`, where the live `index.html` resides.
3. Upload the changed public files under their exact repository names and paths, preserving letter case. When HTML references a new asset, upload the asset first. For a README-only change, commit the documentation to Git. There is nothing to upload to the website.
4. Open the affected production URLs and refresh. Check both language versions for a paired change, then verify any affected resource, link, player, or preview image.
