---
publishedAt: "2026-10-06T21:38:27+08:00"
updatedAt: "2026-12-31T08:44:03+08:00"
---

# Anime archive entries

Add one `.mdx` file per anime under the matching language folder:
`content/anime/id/`, `content/anime/en/`, or `content/anime/zh/`. Keep
landscape images in `public/images/anime/<slug>/` and use their public paths
in the `images` list. Each entry supports one to five images; only one is
shown at a time.

```md
---
year: 2026
watchedAt: "2026-06-14"
title: "Anime title"
description: "Your description or notes about the anime."
images:
  - "/images/anime/sample-landscape-1.svg"
  - "/images/anime/sample-landscape-2.svg"
rating: 7
episodeDurationMinutes: 24
pinned: false
categories:
  - Comedy
  - Fantasy
---
```

`year` is the archive category used to group entries. `watchedAt` is the viewing
date in `YYYY-MM-DD` format. It is displayed beside the anime title and entries
are ordered newest-first by this date. `rating` ranges from 0 to 10 in 0.5
increments and is displayed as five gold stars (one star per two points,
including half-stars).
`episodeDurationMinutes` must be from 20 to 40.
Set `pinned: true` to keep an anime above all unpinned entries. Omit the field
or use `false` for a regular entry. Pinned entries have no special visual
marker. The archive initially shows 20 anime and the round down-arrow button
reveals 20 more at a time.

The `id`, `en`, and `zh` folders should contain matching `.mdx` filenames so
each anime appears in all three language archives. Localize the title,
description, and categories while keeping each entry's viewing details and
images aligned. The sample landscape illustrations are shared across all
three languages.
