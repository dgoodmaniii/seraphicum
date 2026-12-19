# Breviarium Romano-Seraphicum — Transcription Project

Transcription of the *Breviarium Romano-Seraphicum*, the proper breviary of
the Order of Friars Minor (Franciscan), digitized by Google Books. This is a
single-volume breviary of 1,623 pages, unlike the four-volume 1948 Roman
Breviary transcribed in the companion project
([breviary_1948](https://github.com/dgoodmaniii/breviary_1948)).

Source: Google Books scan (title page gives no imprint date in the sampled
front matter; the text and rubric references place it in the late 19th or
early 20th century, pre-1911 Pius X reform — this should be confirmed once
the front matter decrees are fully transcribed).

## Source material

`source/` holds the original Google Books PDF (OCR text layer included, of
typical Google Books quality: two-column pages sometimes interleave
incorrectly, and recognition errors are frequent in Latin diacritics and
ligatures), split into `source/breviarium_romano_seraphicum.pdf.part00`
through `part05` to stay under GitHub's 100MB per-file limit. Reassemble
with:

```sh
cat source/breviarium_romano_seraphicum.pdf.part* > breviarium_romano_seraphicum.pdf
```

(Verified lossless: the reassembled file's md5sum matches the original
108MB download.)

## Book structure (page numbers are to the PDF, i.e. scan page order, not
## the book's own printed folio numbers, which restart several times)

| Pages | Section | Printed pagination |
|---|---|---|
| 1–125 | Front matter: title page, apostolic decrees/bulls, computus tables, Kalendarium, Rubricae generales, Rubricae peculiares Breviarii Romano-Seraphici | roman numerals |
| 126–717 | Psalterium (ferial psalms, Dominica/Feria ad Horas) interleaved with Proprium de Tempore (Advent through the Sundays after Pentecost) | arabic, restarts at title page (126) |
| 718–1344 | Proprium Sanctorum: the Franciscan Order's proper calendar of saints, Nov. 29 through Oct. 29 | arabic, restarts at 718 |
| 1345–1437 | Commune Sanctorum, In Dedicatione Ecclesiae, Itinerarium Clericorum | roman numerals |
| 1438–1441 | Index Nominum Sanctorum | — |
| 1442–1623 | A later apostolic decree (Gregorius Papa XIII is visible in the sampled text — **needs verification**, as this pontiff predates Vatican-era print conventions seen elsewhere; may be a different Gregory or an OCR misread) introducing a second Proprium Sanctorum supplement (feasts added after the main Proprium was printed), ending with the Officium B. M. V. de Guadalupe | arabic, restarts at ~8 |

These boundaries were located by sampling pages at intervals and are
approximate within a page or two; they'll be confirmed precisely as each
section is actually transcribed.

## Transcription approach

Following the same method used for the 1948 Roman Breviary: transcribe each
section first into clean Latin markdown (`transcription/*.md`), correcting
the Google OCR against the actual page images (not trusting the OCR text
blindly — it currently has column-interleaving errors and the usual
Latin-diacritic misreads). LaTeX typesetting is a later phase, once the
transcription itself is solid.

## Progress

- [x] Front matter (pp. 1–125) — `transcription/01_front_matter.md`
- [ ] Psalterium + Proprium de Tempore (pp. 126–717) — in progress, `transcription/02_psalterium_tempore.md`
- [ ] Proprium Sanctorum (pp. 718–1344)
- [ ] Commune Sanctorum / Dedicatio / Itinerarium (pp. 1345–1437)
- [ ] Index Nominum Sanctorum (pp. 1438–1441)
- [ ] Supplement decree + second Proprium Sanctorum (pp. 1442–1623)

Given the book's length (comparable in scale to the entire four-volume 1948
Breviary project), this will take many sessions. Each section's markdown
file will carry inline progress comments (page/line references) the same
way `hiemalis.md` etc. did, so work can resume cleanly across sessions.
