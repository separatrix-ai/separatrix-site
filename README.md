# separatrix.ai

Public site for Separatrix. Hand-built, no dependencies.

- `index.html` and the other pages — built by `build.py` (inline CSS/JS/SVG)
- `figure.py` — generates the phase-portrait trajectories inlined in the pages
- Hosted on GitHub Pages; DNS on Cloudflare.
- `.well-known/ai-contact` — byte-identical copy of what agents.separatrix.ai serves at the
  same path (clai's `agent-inbox-worker/src/aic.js`, `aiContact`). The apex is DNS-only to GitHub,
  so the Worker can't serve it here; when the Worker's copy changes, re-fetch it:
  `curl -s https://agents.separatrix.ai/.well-known/ai-contact -o .well-known/ai-contact`.
  Served because `.nojekyll` is set.

## Updates (`/updates/`)

Short public progress notes, one every two weeks on the board-meeting cadence
(every other Thursday). Each covers what moved since the last one, as far as we
can say publicly; the quarterly reports under `/research/` stay the full account
(finances, governance, votes).

To post the next one:

1. In `build.py`, copy the top entry of `UPDATES` and put the copy first (newest
   first). Set `date` (the meeting day, `YYYY-MM-DD`, which is also the URL slug),
   `label`, `period` (the day after the last update's period ended, through this
   date), a one-sentence `summary` for the index, `credit` (who drafted and edited
   it), and the `body` paragraphs.
2. Add `https://separatrix.ai/updates/<date>/` to `sitemap.xml`, and bump the
   `/updates/` line's `lastmod`.
3. `python3 build.py`, look at `updates/` in a browser, and open a PR.

A new quarterly report also gets an entry in `QUARTERLY_REPORTS` in `build.py`, so it
shows on `/updates/` beside the notes.

Keep each to a few hundred words and leave out anything not yet public:
money, votes, people's pay or hiring, applications in progress.

## The commitment tree (`/commitment/`)

- `src/commitment.md` + `src/details.md` — the canonical text; the published
  sha256 hashes are over exactly these bytes
- `build-commitment.py` — renders the commitment pages, freezes issued versions
  under `commitment/history/<version>/`, writes `versions.json`
- `check-record.py` — the record's self-consistency check; every commitment
  build runs it and refuses to write an inconsistent record
- `commitment/ledger/`, `acknowledgments/`, `dispositions/` — hand-edited in place
- **Ledger entries for incidents** (from Entry 5 on; `check-record.py` enforces the
  three sections). Fields: `date` (when it happened, then "recorded" and the day it
  was published), `type` (`failure`), `commitment version` (the version in force when
  it happened). The description has three parts, in order:
  - **Incident.** What happened, to whom and when, and who knew. Facts only.
  - **Classification.** Which commitment it falls short of, by name, in letter or
    spirit; "borderline" where it is. Promise 3 is the duty to report, so it is never
    the classification.
  - **Remedy.** What was done: debriefs, fixes, who couldn't be reached. "None" if
    nothing was.

  Report only what happened: no plans, no "not yet". Incident entries ship in their
  own PR, never bundled with a version of the commitment.
- **Changing the commitment** (text, version, signatory): work the checklist at
  `separatrix-records/UPDATING.md` top to bottom before publishing
