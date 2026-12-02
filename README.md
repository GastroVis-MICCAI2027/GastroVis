# GastroVis

**Proposed MICCAI 2027 EndoVis subchallenge:** semantic segmentation and surgical workflow recognition in laparoscopic gastrectomy.

> This is a working brief based on the proposal and dataset materials, the ISSAS Web implementation, and the available demo-data sample. The challenge is proposed, not yet confirmed as an accepted EndoVis subchallenge. Counts that differ between source documents are called out below rather than silently reconciled.

## Project in brief

GastroVis is built around **Gastro28**, a gastrectomy video dataset focused on lymph-node Station 8a dissection. Its distinguishing combination is pixel-level masks for fine anatomy—including named vessels—and temporal labels for the surgical workflow on the same procedures. The project also has **ISSAS**, a SAM2-assisted, human-in-the-loop annotation system, and an existing benchmark of segmentation, phase-recognition, and video–text methods.

The clinical motivation is that gastrectomy and Station 8a dissection are underrepresented in surgical-video benchmarks, while recognizing small vascular structures and procedural context is relevant to surgical scene understanding.

## Proposed challenge design

The [MICCAI 2027 Gastro28 Challenge proposal](<../pre/MICCAI 2027 Gastro28 Challenge.pptx>) describes three tracks. Teams may enter one or more tracks, and the proposal says all tracks use video input:

| Track | Required predictions | Proposal-level description |
|---|---|---|
| **A — Segmentation** | Semantic masks | Predict labels on designated keyframes. |
| **B — Workflow** | Phase intervals / sequence | Recognize the seven Station 8a workflow phases over time. |
| **C — Joint** | Masks and phase sequence | Evaluate both tasks; the proposal suggests a joint score based on the mean of the task scores, while also reporting both individual scores. |

The proposal includes approximately 700 surgeon-authored clip descriptions as optional training supervision. A separate vision–language experiment is discussed, but **it is not one of the three defined challenge tracks yet**. The benchmark manuscript also evaluates video–text retrieval; do not assume that is part of the challenge without a design decision.

### Current phase labels

1. Duodenum transection
2. Hepatic artery exposure
3. Ligament incision
4. Right gastric division
5. Hepatic artery dissection
6. Common hepatic dissection
7. Coronary vein division

The final prediction format, inference contract, eligibility rules, external-data policy, detailed scoring, and train/validation/test protocol still need to be fixed in the official challenge design.

## Dataset and annotations

The [benchmark manuscript draft](../pre/Gastro28_Benchmark.pdf) describes source recordings from laparoscopic radical total and distal gastrectomies at Prince of Wales Hospital, CUHK, collected during 2021–2025. It reports 173.5 hours of source video and 22.8 hours focused on Station 8a. The manuscript says the underlying research had ethics approval and recordings were de-identified before analysis; data-release permissions and conditions must still be confirmed for the challenge.

### Current semantic taxonomy

The current default class files are [`gastro28.yaml`](../sam2/ISSAS_Web/class_files/gastro28.yaml) and [`gastro28.json`](../sam2/ISSAS_Web/class_files/gastro28.json). They encode **27 foreground classes** with IDs 1–27; **ID 0 is background**, giving 28 labels if background is counted.

| Scientific grouping in the manuscript | Number | Classes |
|---|---:|---|
| Instruments | 13 | Curved grasper, Straight grasper, Irrigation tube, Harmonic scalpel, Stapler, Hem-o-lok, Gauze, Endoscopic scissor, Needle holder, Needle, Suture, Hemoloc applier, Ligasure |
| Organs | 4 | Pancreas, Liver, Gallbladder, Stomach |
| Tissues | 2 | Duodenal stump, Falciform ligament |
| Named vascular structures | 7 | Common hepatic artery, Proper hepatic artery, Gastroduodenal artery, Left gastric artery, Right gastric artery, Left gastric vein, Right gastric vein |
| Alarm region | 1 | Blood pool |

The app's current class picker groups labels broadly as **Tissue & organs** and **Instruments**; that UI grouping is not the same as the more detailed scientific taxonomy above. The default class file also spells “Endoscopic scissor” as `Nndoscopic scissor`; standardize this before producing public class documentation or final labels.

### Other supervision

The manuscript describes seven phase labels across the same case set and 700 60-second contextual clips with surgeon-authored descriptions. The described text fields cover action, intent, tissue state, visibility (including smoke, bleeding, and occlusion), and free-form context. This paired supervision could support optional-data or vision–language analyses, subject to the final challenge rules.

## ISSAS Web: current annotation tooling

The source at [`sam2/ISSAS_Web`](../sam2/ISSAS_Web/README.md) is a local browser application backed by FastAPI and SAM2. It currently provides:

- **Spatial annotation:** load ordered image frames; create class-labeled objects; prompt SAM2 with points or boxes; refine masks; propagate masks through a sequence and reseed after corrections.
- **Mask tools and exports:** manual editing, smoothing/morphology/component post-processing, palette-indexed PNG masks, optional YOLO polygon TXT, and optional storage of SAM2-initial masks for comparison.
- **Temporal annotation:** a separate workflow page with video playback, editable start/end intervals for phases, notes, undo/redo, and CSV import/export. The HTML workflow annotator can run in a browser without SAM2.
- **Review and quality control:** compare annotations, calculate per-class agreement metrics (including Dice, IoU, Hausdorff distance, and HD95), inspect shared frames, and save refinements.
- **Context support:** link sampled frames to their source video and view nearby video; record structured textual context in JSON.
- **Class configuration:** load grouped or flat JSON/YAML class maps; the default Gastro28 map has 27 foreground classes.

The repository README says image/video data and model checkpoints are not uploaded to an external server. It also describes the application as local and single-user. **Deployment note:** `server.py` currently defaults to binding `0.0.0.0`, which exposes the service on available network interfaces; for strictly local use, set `ISSAS_HOST=127.0.0.1` and do not forward/expose the port. The current tool is an annotation/review application, not yet a participant-facing challenge submission or evaluation service.

## Demo-data sample inspected

The supplied [`demo_data`](../demo_data) directory is a **sample**, not a complete inventory of the stated dataset. It contains one case (`S01`): one H.264 MP4 (3,840 × 2,160, 30 fps, about 40.5 minutes), 25 JPG frames (1,920 × 1,080), 25 PNG masks, 25 YOLO-format polygon TXT files, and two prompt JSON files. The sample demonstrates the image/mask/label pairing and a separate source video.

The sample prompt JSONs contain annotation-author metadata and timestamps. Review and remove or protect such metadata, along with any potentially identifying video content, before a public release.

The project owner's working full-dataset estimate is **28 cases, 28 labels including background, about 2,000 video files, and about 8,000 annotated frames**. The one-case demo does not independently verify those full-dataset totals or the proposed train/test partition.

## Counts and version discrepancies to resolve

The materials do not yet agree on all release statistics:

- The challenge proposal and benchmark manuscript use **28 cases**. The separate [`dataset.pptx`](../pre/dataset.pptx) reports **29 collected cases**.
- The manuscript reports **7,719** mask-annotated keyframes; the proposal rounds this to about **8,000**. The dataset deck reports **8,180** researcher-annotated frames in its progress table.
- The current class map and manuscript support **27 foreground classes plus background**. An earlier dataset-deck slide says **25 mask classes**.
- The manuscript benchmark uses **case-level five-fold cross-validation**. The challenge proposal instead refers to a shared patient-level test split with test labels withheld. The final challenge split and evaluation protocol are not established by the benchmark results.

Before submitting the challenge design or publishing the homepage, reconcile these against the release-ready data manifest and annotation protocol. In particular, distinguish total videos from the 700 selected contextual clips and from the approximately 8,000 labeled keyframes.

## Baseline and evaluation context

The benchmark draft reports five-fold case-level results, including:

- Segmentation: SegFormer, 60.3% mDice; prompt-based SAM3 with box prompts, 90.6% mDice.
- Workflow recognition: Video Mamba, 69.7% framewise accuracy.
- Video–text retrieval: evaluated as a separate benchmark task.

The challenge proposal names SegFormer and Video Mamba as starter baselines and suggests a joint score from the segmentation and workflow scores. These are **draft benchmark/proposal figures**, not final challenge rules or guaranteed participant baselines. Ensure the submitted interface and scoring are fair and reproducible, especially if comparing automatic submissions with prompt-based methods.

## Proposed schedule (from the current proposal)

- **4 December 2026:** Letter of Intent due.
- **8 January 2027:** Full proposal due.
- **27 September or 1 October 2027:** Proposed in-person satellite event in Auckland; confirm the final date and venue.

These are proposal-material dates and should be checked against the current MICCAI and EndoVis instructions.

## Decisions and next work

1. Confirm EndoVis acceptance, the official 2027 challenge requirements, and platform expectations.
2. Reconcile case, video, frame, and class counts; publish one canonical manifest.
3. Finalize task definitions, model I/O, hidden-test design, metrics, joint ranking, baselines, and external-data rules.
4. Confirm ethics, de-identification, data-use terms, and which platform may host or process the videos.
5. Package starter code and test containers/evaluation end-to-end before publishing submission instructions.
6. Build a GitHub Pages site as the public-facing overview; use the approved challenge platform as the source of truth for registration, controlled data access, submissions, and leaderboard.

## Materials reviewed

- [`MICCAI 2027 Gastro28 Challenge.pptx`](<../pre/MICCAI 2027 Gastro28 Challenge.pptx>)
- [`dataset.pptx`](../pre/dataset.pptx)
- [`Gastro28_Benchmark.pdf`](../pre/Gastro28_Benchmark.pdf)
- [`ISSAS Web README`](../sam2/ISSAS_Web/README.md), app/server source, workflow annotator, class configuration and export code
- One-case sample under [`demo_data/S01`](../demo_data/S01)
