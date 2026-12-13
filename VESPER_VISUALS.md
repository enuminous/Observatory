# Vesper visualization integration

This repository now carries editable Hesper/Vesper playbooks and a machine-readable visualization manifest. The upstream Vesper Studio README documents browser-based rendering and PNG/GIF export, but does not document a stable headless CLI/API. Accordingly, CI validates source inputs and records immutable provenance; it does **not** claim to have rendered Vesper PNG/GIF assets. Browser rendering remains an explicit next adapter step.

## Contents
- `.vesper/manifest.json`: scene registry and input/output intent.
- `.vesper/*.hes`: editable scene playbooks.
- `.github/workflows/vesper-visuals.yml`: validation and provenance artifact workflow.
- CI artifact: `vesper-provenance.json`.

Open playbooks in [Vesper Studio](https://vesper.cicada71.net/). Use the scene language documented in [meta-introspector/vesper-studio](https://github.com/meta-introspector/vesper-studio).

Scientific status is inherited from source records. A visualization is not evidence of physical validity; simulated, hypothetical, unresolved and verified results must remain distinct.
