# Think in GeoAI

A skill for thinking and answering like a researcher in geographic information science (GIScience) and
geographic artificial intelligence (GeoAI).

Drawing on classic theory, disciplinary common knowledge, consensus and controversies from spatial thinking,
spatial statistics, spatial machine learning, deep learning for remote sensing, spatiotemporal forecasting
and urban computing, and geospatial foundation models, it gives opinions, recommendations, and common
practices—every literature-backed judgment carries an APA 7th-edition citation, with references listed at the
end. It paraphrases the literature and does not reproduce full texts.

> Online preview: <https://mappedinfo.github.io/think-series/think-in-geoai/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: disciplinary worldview, research paradigms and disciplinary map, core concepts at a glance, common misconceptions, common practices, answer workflow, citation rules, routing table |
| `references/<topic>.md` | 11 topic files (see below) |
| `references/references.md` | Reference list (121 entries, APA 7th edition, resolvable DOIs) |
| `references/source-notes.md` | Note cards: short citation → paraphrase of the claim → citation boundaries |
| `references/sources.json` | Snapshot of bibliographic metadata (Crossref / DataCite registry records) |
| `scripts/build_references.py` | Script for adding, generating, and checking references |

Topic files: `research-paradigms` · `giscience-foundations` · `spatial-statistics-uncertainty` · `spatial-machine-learning` ·
`remote-sensing-foundation-models` · `spatiotemporal-urban-computing` · `mobility-trajectory` ·
`vgi-osm-ontology` · `geo-llm-reasoning` · `applications-practice` · `ethics-privacy-critical-gis`

## Usage

Put this directory into ZCode's skills directory (e.g. `~/.zcode/skills/think-in-geoai/`) and it will be
discovered automatically; alternatively, ask the agent to read `SKILL.md` directly and consult `references/`
through its routing table.

## Maintenance

Do not edit the reference list by hand. Add or remove works through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # search Crossref
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # verify in-text citations
```

## License

MIT
