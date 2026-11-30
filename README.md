# Parametric weave generation and periodic structural analysis

This repository contains the source code and experiment records for *A Unified Parametric Generation Method for Multiple Weave Structures and Its System Implementation*. The complete weave-0421 application is in `source_code/`, including the Flask backend, HTML/CSS/JavaScript frontend, nine weave generators, shared parameter validation and the natural-language assistant. The repository also provides pinned dependencies, machine-readable cases, complete demonstration matrices, archived model responses and verification scripts. No API credentials are included.

## Start here

Use 64-bit CPython **3.12.14**. From the repository root:

```text
python -m venv .venv
```

Activate the environment (`.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS/Linux), then run:

```text
python -m pip install -r requirements.txt
python scripts/verify_all.py
```

The offline command checks package hashes, the 27 generation cases, the 29 demonstration matrices, the cells of the 27 embedded figure panels, deterministic input rejection, the real Flask generation endpoint, static resources, the 65 project unit tests, archived language outputs, the AdaCAD comparison and exhaustive periodic-metric checks. Generated reports are written to `reports/runtime/`. No model service or API key is needed, and no original online experiment is rerun.

The recorded repository check used Windows 11, 64 bit, build **26220.5770**, CPython **3.12.14**, NumPy **2.3.5**, Flask **3.1.3**, Flask-CORS **6.0.5**, Requests **2.34.2** and Pillow **13.0.0**. The root `requirements.txt` pins the direct and transitive Python packages. Pillow reads the archived figure panels; it is a verification utility rather than a backend generation dependency. The application libraries were installed and tested specifically for this repository. They are not retrospectively assigned to the historical screenshots or online evaluations. Numerical verification originally used the recorded Python/NumPy versions without the web application.

## Files and evidence

| Location | Contents |
| --- | --- |
| `source_code/` | Complete current Python/HTML/CSS/JavaScript implementation and existing tests; local credentials and caches excluded. |
| `parameter_schema.json` | JSON Schema for all nine `/api/generate` request types, plus explicit cross-field conditions. |
| `matrix_interface.json` | Axis assignment, zero-based indexing, storage/textile orientations, face and repeat conventions. |
| `generation_test_cases.json` | The exact 27 input configurations in Figs. 4–12. |
| `demonstration_matrices.json` | All 29 complete binary matrices: Fig. 3(b), the 27 panels of Figs. 4–12, and the 8 × 14 analysis matrix for Figs. 13–14/Table 8. |
| `figures/` | Original embedded PNG panels from the manuscript; original SVG versions of Figs. 4–6 are also retained. |
| `llm_test_cases.json` | The original 99 scenarios, 126 request turns and unchanged reference labels. |
| `experiments/llm/` | Exact prompts, configurations, raw responses, frozen source snapshots, original scripts and baseline/control records. |
| `experiments/ambiguity/` | Original failed ambiguity cases and the successive repair regressions, with raw model text and final application outputs kept separately. |
| `experiments/adacad/` | All 18 formal cases, eight calibration cases, frozen mapping protocol, original library outputs and source files. |
| `tests/` and `scripts/` | Independent formula reference, circular-component metric oracle and portable execution entry points. |
| `reports/recorded/` | Results of the package verification and original-operation replay. |
| `SHA256SUMS.json` | SHA-256 hashes of the supplied files, excluding generated runtime outputs. |

The `source_provenance.json` manifest identifies the separate versions. `source_code/requirements.txt` preserves the project's original minimum declarations; install the **root pinned requirements file** to reproduce the tested verification environment. Gunicorn was a declared optional deployment dependency in the original project and was not used in the Windows package checks. No production deployment is verified here.

## Generation and matrix conventions

`parameter_schema.json` describes structural JSON types and local limits. JSON Schema alone does not enforce equal vector lengths, coprimality, the curved-twill phase-closure condition or predicted allocation size. The supplied deterministic validator in `source_code/weave_validation.py` enforces those conditions. Each public generation entry applies it before dispatch. The machine-readable files retain the implementation's canonical keys and enum values; English weave labels are used at the API boundary, while some internal enum values are Chinese strings. Read and write the files as UTF-8.

Rows represent weft yarns and columns warp yarns. Storage begins at the top-left with zero-based indices, rows increase downward and columns rightward. Textile weft-position indices increase upward from the bottom-left. State 1 means warp over on the displayed reference face; 0 means weft over. Array dimensions specify the returned tile, not necessarily its smallest fundamental repeat. Colour periods are independent of structure periods; Fig. 3's 11 × 11 structure and 11A:11B sequences combine to a 22 × 22 colour/structure repeat.

The 27 production matrices are compared directly with the independently coded cell formulas and the archived demonstration matrices, without alignment, cropping or resizing. The embedded figure cells are sampled separately against those matrices. In particular, Fig. 8(a) and Fig. 8(c) match the current independent reference and the actual embedded images. An older ZIP or a differently oriented reference must not be substituted without checking its source and conventions.

Independent textbook cell arrays were not supplied with these records. The author-checked textbook comparison in Table 6 is not recertified by generating a second copy of our own matrices. No textbook image is redistributed here. Fig. 3(a) and Fig. 15 are conversational illustrations; they do not contribute additional matrix cases or extraction-accuracy requests.

## Original language evaluation and later ambiguity repair

The original **99 scenarios / 126 turns** use `experiments/llm/new_requests/source/` and that directory's exact `prompt.txt`, metadata and responses. Its 17 recorded source hashes are verified. Offline replay uses the saved responses, not a new model inference: all 126 application summaries and matrix digests are reproduced. The original 54 complete requests retain **54/54** parameter extraction, **192/192** required parameter values and **51/54** correct generations. The three unnecessary-confirmation failures remain present. The 54 turns requiring clarification or rejection produce no matrix. The matched deterministic-parser baseline is 1/54. The nine compact native-format controls are a separate post-primary set, not the nine conversational slash examples within the 54 complete requests.

The old-version matched comparison and development regressions are also preserved; they do not change the primary denominator. The original labels were checked and confirmed by the author; annotation provenance is recorded explicitly.

The repaired application and prompt are different versions. The nine known ambiguity cases in `experiments/ambiguity/修复回归_v4_20261127/` are replayed with that version's frozen processor and prompt. They retain the parameters and produce clarification without invoking a generator. Raw model explanations and application-generated domain alternatives are distinct evidence. Per-case archived semantic-review fields have not been overwritten. The original failure logs and intermediate repair versions are retained. This is known-case application regression, not a held-out LLM accuracy estimate. The 51/54 result is not attributed to this repaired processor.

An optional **new online run**, using the historical core prompt/processor and your own service account, is available:

```text
python scripts/run_live_llm.py --allow-live
```

First set `QIANWEN_API_KEY` in your environment. This opt-in command makes 126 service requests, uses two independent scenario workers, never overwrites the archived results and writes a new timestamped directory. It uses qwen3.7-plus, temperature 0.0, top_p 1.0, max_tokens 1024, enable_thinking false, JSON object mode and at most ten preceding conversation messages. No random seed is supplied. The provider exposes a service alias rather than an immutable model checkpoint; future online outputs are not guaranteed identical. These new calls were **not** made while preparing these records.

## Rebuild the original AdaCAD outputs

Python verification first checks the archived original matrices and the 114 upstream TypeScript source hashes. To execute the original library operations again, install Node **24.22.1** and pnpm **11.25.0**, then install the exact packages in `experiments/adacad/package.json` (TypeScript **5.9.2**, mathjs **15.1.0**):

```text
cd experiments/adacad
pnpm install --frozen-lockfile --ignore-scripts
node run_operations.cjs formal_cases.json ../../reports/runtime/adacad_regenerated.json
cd ../..
python scripts/verify_adacad.py
```

The original `pnpm-lock.yaml` pins the transitive Node dependencies. No replacement formulas or mock AdaCAD operations are used. The runner only adapts the location of the included source tree; its original local compilation directory is retained. Source comes from AdaCAD commit `b3082823852a5e98c9b78d95feadc6b509060d33`, drafting-library version 1.3.31. The supplied operation replay reproduced all 18 archived raw outputs. Six pairs match before mapping and all 18 after the frozen mappings, with zero aligned differences. Direct comparisons require equal original dimensions; no clipping is used. This is a generation-consistency comparison, not a performance or usability benchmark.

## Run the prototype

```text
python source_code/server.py
```

Open `http://localhost:8080`. Deterministic generation and the static interface run without a model key. For live chat, set your own `QIANWEN_API_KEY`, or copy `ai_config.example.json` to `ai_config.json` and fill it locally. Do not redistribute that filled file. Environment variables take precedence.

The complete source retains legacy image/DY export controls. Their presence is not evidence of a validated production format, round-trip conversion or loom compatibility. No equipment import, manufacturing or physical fabric test is asserted. The appearance module is a schematic two-dimensional colour preview, not physically based fabric simulation. The independent metric tests do not by themselves certify every browser display path or physical fabric property. The reference utility also retains target-state run descriptors as optional diagnostics; the manuscript’s Average Float Length uses both states and is computed as repeat length divided by periodic interlacing count.

## Third-party materials

AdaCAD source and attribution retain LGPL-3.0-or-later. Its operation code is unchanged. html2canvas 1.4.1 retains its MIT notice. License texts and source links are in `third_party_licenses/` and `THIRD_PARTY_NOTICES.md`. The author-owned application retains its existing ownership and licensing; third-party notices are preserved.

## File integrity

`SHA256SUMS.json` records the supplied files. `.gitattributes` preserves their original bytes by disabling automatic line-ending conversion. Generated runtime reports, environments, private configuration and installed dependencies are excluded by `.gitignore`.
