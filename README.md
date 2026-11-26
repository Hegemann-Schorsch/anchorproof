# anchorproof

*Provenance layer for verifiable LLM analysis of public documents.*

## Kurzfassung (Deutsch)

anchorproof ist eine geplante Open-Source-Python-Bibliothek, die KI-Auswertungen öffentlicher Dokumente nachprüfbar macht. Jede Aussage eines Sprachmodells muss auf eine konkrete Textstelle im Quelldokument verweisen, und ein Prüfprogramm kontrolliert, ob das Zitat dort tatsächlich steht. Aussagen ohne gültigen Beleg werden verworfen. Erste Anwendungen sind Plenarprotokolle des Bundestags und des Hessischen Landtags sowie daraus erzeugtes Unterrichtsmaterial.

## Status

Pre-alpha. This repository currently contains only this README: the project outline and the planned repository structure. No code or specification files have been published yet. Development of the full library is planned for 2027; we have applied to the Prototype Fund.

There is no package to install yet.

## Problem

Language models can summarize parliamentary records and other public documents in seconds, but they also produce statements that the source does not support. A reader cannot tell a grounded sentence from an invented one without going back to the original. For civic information and teaching material, that makes unverified model output unusable.

## Approach

- **Anchor-or-drop.** Every statement a model produces (a *claim*) must carry at least one anchor: a source paragraph and a character range within it. A verifier checks in code that the quoted text is really there. A claim without a valid anchor is not published.
- **Evidence-first schemas.** In the structured model output, the anchors come before the statement, so the model selects its evidence before it writes the sentence.
- **Lossless map-reduce per agenda item.** A long document is processed agenda item by agenda item and then combined, instead of being squeezed into a single prompt. Claims keep their anchors through every step.
- **Verifier.** Five checks: structure (A), verbatim quotes (B), paraphrase via natural-language inference (C), lineage (D) and balance (E).
- **Content-addressed audit manifests.** Every run produces a manifest with the hashes of the source document, the prompts, the criteria, the model and the resulting claims, so the run can be audited later.
- **Model-agnostic gateway.** Models are called through one gateway, including a vLLM backend for open-weight models.

A verified claim is anchored, not necessarily true: the verifier confirms that the source says what the claim cites, not that the speaker was right. Bias cannot be detected by checking anchors either, which is why bias screening is part of the planned benchmark.

First planned applications are the plenary protocols of the German Bundestag and the Hessian Landtag, and open educational resources generated from them.

## Architecture (planned)

Four pillars form the library. A benchmark evaluates it, and an application layer builds on it. None of these components exists yet.

```mermaid
flowchart LR
    docs[("Public documents<br/>e.g. plenary protocols")]

    subgraph lib["anchorproof library"]
        spec["1 Spec & Indexer<br/>schemas, source nodes, hashes"]
        gateway["2 Gateway & Map-Reduce<br/>model calls per agenda item"]
        verifier["3 Verifier<br/>anchor-or-drop checks"]
        inspector["4 Inspector<br/>web component for readers"]
    end

    manifest[["Audit manifest"]]
    bench["Bench<br/>gold set, adversarial set,<br/>bias screening"]

    subgraph apps["Application layer"]
        oer["OER generator<br/>teaching material"]
        ref["bundestakt.de<br/>reference installation"]
    end

    docs --> spec --> gateway --> verifier --> inspector
    verifier --> manifest
    bench -.-> gateway
    bench -.-> verifier
    inspector --> oer
    inspector --> ref
```

## Open standards

| Standard | Used for |
|---|---|
| JSON Schema 2020-12 | Data formats for source nodes, claims and audit manifests |
| W3C Web Annotation Data Model | Anchors as text position and text quote selectors |
| W3C PROV-O | Provenance of documents, runs, claims and manifests |
| OParl 1.1 | Mapping to parliamentary information systems |
| SHA-256 | Content addressing of texts, inputs and manifests |
| Web Components | The inspector, embeddable in any website |
| H5P | Export of interactive teaching material |

## Planned repository structure

This is the structure the repository will have once the initial skeleton is in place: the specification draft, the architecture documents and one small tested building block (anchor verification). Only `README.md` exists today.

```text
anchorproof/
├── README.md                              # this file
├── LICENSE                                # Apache License 2.0, original text
├── NOTICE                                 # copyright notice
├── CONTRIBUTING.md                        # dev setup, conventions, Developer Certificate of Origin
├── CODE_OF_CONDUCT.md                     # Contributor Covenant 2.1
├── SECURITY.md                            # how to report a vulnerability
├── ROADMAP.md                             # milestones M1–M6
├── pyproject.toml                         # packaging (hatchling, src layout, Python >= 3.11), ruff, mypy, pytest
├── .gitignore                             # files kept out of version control
├── .editorconfig                          # shared editor settings
├── spec/
│   ├── README.md                          # the schemas explained; mappings to Web Annotation, PROV-O, OParl
│   ├── source-node.schema.json            # a paragraph of a source document, with its SHA-256
│   ├── attributed-claim.schema.json       # a model statement with its anchors and verification result
│   ├── audit-manifest.schema.json         # content-addressed record of one run
│   └── examples/
│       ├── source-node.example.json       # synthetic source paragraph
│       ├── attributed-claim.example.json  # claim anchored in that paragraph
│       └── audit-manifest.example.json    # manifest containing that claim
├── src/anchorproof/
│   ├── __init__.py                        # public API and version
│   ├── py.typed                           # marks the package as typed
│   ├── normalize.py                       # text canonicalization and SHA-256 hashing
│   ├── anchor.py                          # anchor verification: is the quote where the anchor says?
│   └── webannotation.py                   # export of an anchor as a W3C Web Annotation
├── tests/
│   ├── test_normalize.py                  # Unicode, whitespace and quotation-mark handling
│   ├── test_anchor.py                     # exact, fuzzy, mismatch, out-of-range and hash-mismatch cases
│   ├── test_webannotation.py              # structure and selectors of the exported annotation
│   └── test_spec.py                       # schemas are valid; examples validate and their hashes match
├── apps/
│   └── oer-generator/README.md            # description of the planned teaching-material generator
├── docs/
│   ├── architecture.md                    # the four pillars, design principles, data flow, limits
│   └── adr/
│       ├── 0001-license-apache-2.md       # why Apache-2.0 rather than MIT
│       └── 0002-anchor-or-drop.md         # why unanchored statements are never published
└── .github/
    ├── workflows/ci.yml                   # ruff, mypy and pytest on Python 3.11 to 3.13
    ├── dependabot.yml                     # weekly dependency updates
    ├── PULL_REQUEST_TEMPLATE.md           # checklist for pull requests
    └── ISSUE_TEMPLATE/
        ├── bug_report.md                  # template for bug reports
        └── feature_request.md             # template for feature requests
```

The library itself will have no runtime dependencies beyond the Python standard library.

## Roadmap

- [ ] **M1: Spec and indexer.** Publish the specification with code generation (Pydantic v2), and build the node store and the diff engine. Add the adapters `bundestag` (XML) and `markdown`, and set up CI.
- [ ] **M2: Gateway and map-reduce.** Build the gateway (LiteLLM, vLLM backend) with a validation retry chain, checks A, B and D, and the map-reduce pipeline. Run a shadow run against an existing one-shot pipeline and start the open-model benchmark.
- [ ] **M3: Paraphrase check and release 0.1.** Add check C (NLI, calibrated), the adapter `landtag` (PDF via Docling, reference: Hessian Landtag, with a configuration schema), and the OParl mapping with contract tests. Build a gold set and an adversarial set, publish a model comparison report, and release 0.1.
- [ ] **M4: OER generator.** Build the OER generator templates and the balance gate (check E), and run a partner review. Start the inspector web component.
- [ ] **M5: Output formats and classroom tests.** Add easy-language output and export to Markdown, PDF and H5P. Take the inspector live and run classroom tests.
- [ ] **M6: Release 1.0.** Incorporate the feedback, write onboarding docs for new corpora, and release 1.0.
- [ ] **Second Stage, Dec 2027 – Mar 2028 (non-code).** Onboard further state parliaments through configuration together with the community, run an OParl pilot, publish a bench leaderboard, and set up governance.

## Contributing

There is no code to contribute to yet. Once there is, contributions will be accepted under the [Developer Certificate of Origin](https://developercertificate.org/): a sign-off on every commit, and no contributor agreement. Until then, questions and feedback are welcome at info@bundestakt.de.

## License

The code will be released under the Apache License 2.0. Planned datasets and teaching material will be released under CC BY 4.0.

## Authors

Niklas Hegemann and Sebastian Schorsch.

Contact: info@bundestakt.de
