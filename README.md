# Fardo data

Offline reading and geographic data for Fardo. The signed manifest points to a complete revision. A path includes the beginning of the file digest. Never replace a file in place. Stage approved editions locally, verify every record and issue a new signed revision. Keep previous files for older readers. Changes to the branch without a new signed manifest do not reach the app.

## Catalog

A single signed schema 3 manifest covers every active object. Minimum app build 37. The app verifies the signature and object digests before activating the revision. The offline copy uses exactly the same files.

- [Academy](content/library/academy) · Three course levels and lesson order keyed by HadeethEnc categories.
- [Library](content/library/shelves) · Reading tracks, category labels, history, encyclopedia, hadith and dua navigation. The Quran passage shelves store verse ranges for stories, supplications and selected reading.
- [Ramadan](content/library/ramadan) · Daily Quran ranges, reading selections and full-month fallback order.
- [Quizzes](content/library/quizzes) · Stable question IDs, chapter numbers, exercise types and categories. Answers are derived from the verified Quran index.
- [Assistant](content/library/assistant) · Search terms and pointers to approved editions. No user messages or server instructions.
- [Languages](content/library/languages) · Arabic, English, Russian, Tajik and Uzbek interface text and month names.

- [Quran](content/quran) · Tanzil Project, Uthmani 1.1. [Original notice](sources/tanzil.txt). The separate index uses [Tanzil metadata](https://tanzil.net/res/text/metadata/quran-data.xml) with localized titles and converted offsets. Display the Arabic original unchanged.
- [Translations of meanings](content/quran/meanings) · Rowwad Translation Center, [QuranEnc.com](https://quranenc.com/en/home). English 1.0.22, Russian 1.0.1, Tajik 1.0.2 and Uzbek 1.0.5. Text and footnotes retained.
- [Tafsir](content/quran/tafsir) · Al-Mukhtasar, Tafsir Center for Quranic Studies via QuranEnc.com. Arabic and Uzbek 1.0.0. The commentary stays separate from the canonical Arabic Quran and from Rowwad translations.
- [Published books](content/library/books) · Unchanged approved IslamHouse editions of An-Nawawi's Forty Hadith (Arabic, English, Russian, Tajik and Uzbek), Fortress of the Muslim (Arabic, English, Tajik and Uzbek) and Riyad as-Salihin (bilingual Arabic-English and two Russian volumes). Original files, author and translator information, edition, page count, reading languages, search capability and SHA-256 are in the signed index.
- [Classical Arabic collections](content/hadith/classical) · open-hadith-data v0.1.0 by samt-qa. Six collections, 34,930 readable records. The signed index records editions, upstream hashes and eight empty source IDs. CC BY 4.0 for structure and collation.
- [Hadith](content/hadith) · [HadeethEnc.com](https://hadeethenc.com/en). Arabic and four translated selections from 2026-12-16, with the Tajik selection updated on 2026-12-18. The original Arabic revision is recorded per entry. Only matched bilingual records are included. These selections do not constitute complete collections.
- [Edition inventory](sources/editions.json) · Publisher terms govern each edition. Preserve all content and version information, credit the publisher, report corrections directly to the respective publisher, keep translations current and never combine them with inappropriate advertisements.
- [Cities](content/geography/cities) · [GeoNames](https://www.geonames.org/) adapted for offline search, CC BY 4.0. [Source registry](sources/registry.json) and [Unicode CLDR notice](sources/Unicode.txt).
- [Coastlines](content/geography/coast) · Made with [Natural Earth](https://www.naturalearthdata.com/), public domain. Simplified land at 1:110m. No borders.
- [Exchange rates](content/finance/ecb) · European Central Bank, [free daily reference data](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml). For information only. The client calculates cross rates. [Terms](https://www.ecb.europa.eu/services/using-our-site/disclaimer/html/index.en.html).
- [Prayer tables](content/prayer) and [supplementary reading](content/library) · Only approved records may be indexed. An empty index means no approved supplemental packs for that category.

Binary names ending in .gz use gzip. Each reading file contains UTF-8 JSON. Cities use SQLite. The manifest contains byte sizes and full SHA-256 digests. This repository distributes public data only.

## Quran recitations

The signed recitation index requires build 37. It covers approved MP3Quran Hafs recitations with source and delivered hashes, chapter coverage and verse timings. The app fetches the immutable MP3 objects on demand. [Publisher terms](https://www.mp3quran.net/eng/privacy).
