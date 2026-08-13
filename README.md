# smaragd-dictionaries

Hunspell dictionaries downloaded on request by [smaragd](https://github.com/ljantzen/smaragd), a markdown notes app, for its optional spell-check feature (`src/spellcheck.rs`, Settings > Spell Check). This repo exists purely to host them at a stable, raw-fetchable URL — it has no build of its own.

The files under each language subdirectory here (`en_US/`, `en_GB/`, `nb_NO/`,
`nn_NO/`, `ka_GE/`, `lt_LT/`, `ru_RU/`, `fa_IR/`, `ie/`, `tk_TM/`, `fr_FR/`,
`es_ES/`, `pt_BR/`, `pt_PT/`, `it_IT/`, `sv_SE/`, `da_DK/`, `de_DE/`, `nl_NL/`,
`pl_PL/`) are **independent, separately licensed works** — third-party Hunspell dictionaries, redistributed
here on their own terms, not part of smaragd's own GPL-3.0-or-later source.
Nothing about being checked into this repository, or being downloaded
alongside smaragd's own binary, changes what license governs them or brings
them under smaragd's license: they're data, kept as genuinely separate files,
never compiled or linked into smaragd (or anything else), only ever read at
runtime by the general-purpose `spellbook` Hunspell engine. This is the "mere
aggregation" case GPLv2 itself describes — placing an independent work
alongside a GPL one on the same distribution medium doesn't bring the
independent work under the GPL, or vice versa.

Each language directory contains:

- the dictionary itself (`<code>.aff`/`<code>.dic`, Hunspell's affix/wordlist
  pair)
- `LICENSE` — that dictionary's own license, copied verbatim from its
  upstream source
- `SOURCE` — exactly where this file came from (upstream repository, path,
  and a pinned commit — never a moving branch), its license and copyright
  holder, confirmation of no modifications, and the date it was last reviewed

The machine-readable index of all of the above — including each file's
expected SHA-256, used by smaragd's downloader to verify a fetch before
keeping it — is `catalog.json` in the [smaragd
repo](https://github.com/ljantzen/smaragd/blob/main/dictionaries/catalog.json)
itself (compiled into the smaragd binary), not duplicated here. `SOURCE`/
`LICENSE` in each directory here are what to read for the human-readable
version of the same facts.

Redistribution here does not imply endorsement of, or by, any upstream
project or author — it's a straightforward "here is a useful independent
tool, properly attributed, on its own terms."
