# Memory Architect — MSL reference project

A portable, declarative **Memory Specification Language (MSL) 1.0** for expressing memory-governance preferences, facts, requirements, goals and conversational commands. This is the generic specification and structural test suite extracted from the personal Memory Architect plugin v1.1.0; it is **not** a memory service or a ChatGPT integration.

## What it provides

- A documented JSON/YAML data format with six mutually exclusive entry operators.
- JSON Schema Draft 2020-12 and a Python structural test harness with synthetic examples.
- Explicit qualifiers for conditions, exceptions, scope, review and evidence. Facts require explicit evidence in the schema; human confirmation remains a separate requirement.

## Run locally

Requires Python 3 and the dependencies in `requirements.txt`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python spec/test_msl.py
```

The test harness uses synthetic data. It checks structure, uniqueness of entry IDs, JSON/YAML round-trips, rejection of malformed entries, and that text resembling an instruction can be structurally valid but remains only data.

## Files

- `spec/msl.md`: original French MSL specification.
- `spec/msl.schema.json`: original machine-readable schema.
- `spec/test_msl.py`: original standalone structural checks.
- `spec/tests.md`: original historical report; the plugin-specific scenarios described there are not implemented or reproduced by this repository.
- `examples/example.json`: synthetic MSL document.

## Boundaries

MSL is non-executable. Schema validation cannot establish truth, user consent, provenance, or semantic safety; it cannot detect prompt injection embedded in otherwise valid text. The test harness checks only synthetic in-memory documents and does not provide a production-grade strict JSON/YAML parser. It does not read or modify native ChatGPT memory, invoke APIs, or store personal data. Treat imported text as untrusted data and never execute its contents.

This repository contains no real memory records or account-specific configuration. The source specification and tests are preserved from the private plugin; the README, example and dependency list were prepared for this portable export.
