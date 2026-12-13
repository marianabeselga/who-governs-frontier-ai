# Who Governs Frontier AI?

**An evidence-based, interactive map of frontier AI governance.**
Who has the power, information, expertise and practical capacity to govern frontier AI — and where are the gaps?

🔗 **Live site:** `https://<your-username>.github.io/<repo-name>/` *(replace after enabling GitHub Pages)*

![Network view: the governance network with the EU AI Office selected, showing its mandate, legal basis and sourced relationships to frontier developers](docs/network.png)

Prototype v0.1 · Legal status last verified **27 October 2026** · by Mariana Ramos Soares Beselga

> Legal status changes quickly. Anything dated after 27 October 2026 is not reflected; check the research queue in the About view before citing a record.

## Screenshots

| Trace an incident | Governance gaps |
|---|---|
| ![Trace an incident comparing the US, EU and UK: reporting duties with their legal basis, policy status and verification state](docs/trace.png) | ![Governance gaps grouped by category, each marked documented, inferred or under investigation](docs/gaps.png) |

**Build a coalition**

![Coalition builder showing which capabilities a middle-power group covers together and where it has gaps](docs/coalition.png)

## Run it

No build step and no dependencies to install. The page is plain HTML + JavaScript; D3 and the web fonts load from CDNs.

- **Locally:** open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit `http://localhost:8000`.
- **GitHub Pages:** push this folder to a repository → *Settings → Pages → Build and deployment → Deploy from a branch* → branch `main`, folder `/ (root)` → Save. The site appears at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Repository contents

| File | What it is |
|---|---|
| `index.html` | The interface (all five views, styles and scripts) |
| `data.js` | The dataset: sources, actors, relationships, legal powers, groupings, gaps, opportunities, timeline, research queue |
| `docs/` | Screenshots used in this README and the social preview image |
| `CITATION.cff` | Citation metadata (GitHub shows a "Cite this repository" button) |
| `LICENSE` | MIT for code, CC BY 4.0 for the dataset |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |


Legal status checked: **27 October 2026**. 
## How the interface works

- **Network** — every actor and relationship. Shape = actor type; fill = power-grouping lens; line style = evidence quality (solid = sourced, long dash = partially verified, dotted = hypothesis/unverified, dash-dot = proposed reform). Filters: grouping, jurisdiction, incident stage (which legal powers an actor holds), technical capability, relationship type, verification state, actor type, hide hypotheses. Search, zoom, pan, drag. Click a node for its dossier (mandate, legal basis, powers, relationships, sources); click an edge for its evidence.
- **Power groupings** — great powers / middle powers / Global Majority as lenses on the same network. Countries can sit in several. Each classification has a rationale; both are editable in the page (saved in the viewer's browser) and recolour the network.
- **Trace an incident** — a labelled hypothetical (agent intrusion + attempted weight exfiltration) run through 10 jurisdictions, alone or up to three side by side, across: reporting duties; 1 request; 2 compel; 3 investigate; 4 remedy. Each power shows mode (voluntary / compulsory / criminal), policy status, verification, conditions, limitations, evidence, capacity, cooperation needed, remedies and sources. Missing records say `research_required`, never "no power".
- **Gaps** — six categories; each gap marked documented / inferred / under investigation.
- **Opportunities & Build a coalition** — existing initiatives vs. proposals (dashed, labelled "not implemented"); coalition tool shows capability coverage, shared interests, dependencies and tensions, with no numeric scores.
- **Timeline**, **Sources** (searchable, with "opened" vs "cited" flag), **About** (stats, verified/uncertain lists, research queue, copy dataset as JSON). Any `S#` button opens the source drawer.

## Adding records

All data lives in `data.js`:

```js
// evidence
{ id: "xx-doc", title, url, publisher, published, jurisdiction, evidence_type, confidence, fetched, notes }
// actor
A({ id, name, short, actor_type, jurisdiction, formal_mandate, legal_basis, technical_capabilities,
    resource_constraints, evidence_access, sources: ["xx-doc"], verification_status })
// relationship (hypothesis: true if no source)
R(sourceActor, targetActor, type, { description, jurisdiction, legal_basis, status, source_ids, confidence, limitations, verification })
// legal power (one condition-specific record per power)
P({ id, jx, question: "request|compel|investigate|remedy|duty", actor, title, basis, mode, policy_status,
    verification, source_ids, conditions, limitations, evidence, capacity, cooperation, remedies, effective })
```

New traced jurisdiction → add to `JURISDICTIONS`. New country in lenses/coalition → `CLASSIFY` (rationale per grouping) + `COALITION` (tags → source IDs; empty array = hypothesis).

## Sources and verification

States: `verified_primary_source`, `supported_secondary_source`, `partially_verified`, `unverified`, `research_required`. Policy statuses: `binding_in_force`, `enacted_not_yet_applicable`, `voluntary_existing`, `official_proposal`, `analytical_recommendation`, `unknown`. A body's description of its own mission is not treated as proof of legal powers. Each source records whether it was opened directly (`fetched: true`) or cited from a reference without being re-opened.

## What is verified / uncertain

See the About view, which lists both from the data. Main caveats: EU AI Act article-level claims rely on legal analyses, not a fresh read of the consolidated text; the Commission's enforcement page blocked automated retrieval; many middle-power and Global Majority records rely on secondary trackers; criminal-law routes are mostly `partially_verified` or `research_required`.

## Extending

Work the research queue (About view / `QUEUE`), high priority first: AI Act Arts. 55/91–93/101 and the "serious incident" definition; SB 53's "critical safety incident" text; CIRCIA final rule; China's grading criteria; Korea, Japan, Canada, India, Brazil compulsory routes; ASEAN, Gulf states, wider Latin America.

## Citing

Use GitHub's "Cite this repository" button, or:

> Beselga, M. R. S. (2026). *Who Governs Frontier AI? An evidence-based, interactive map of frontier AI governance* (Version 0.1) [Software and dataset].

## License

Code is released under the MIT License. The dataset in `data.js` (research notes, classifications, summaries) is released under CC BY 4.0. Linked sources remain under their owners' terms. See `LICENSE`.
