# METRICS3.1
The METRICS3.1 repository provides a design and signoff data feedback standard for agentic EDA.
METRICS3.1 aims to turn digital IC design data and engineering actions into traceable, reusable records for model training, agent development, and closed-loop optimization. This repository brings together the draft specification, parsing tools and experimental data used to develop and validate it.

## Contents

- [Motivation](#motivation)
- [Research Scope](#research-scope)
- [Decision-Oriented Design State Representation](#decision-oriented-design-state-representation)
- [From Archived Evidence to Agent Samples](#from-archived-evidence-to-agent-samples)
- [Intended Deliverables](#intended-deliverables)
- [Repository Structure](#repository-structure)
- [METRICS3.1 Architecture](#metrics3.1-architecture)
- [Seven Record Types and Naming Conventions](#seven-record-types-and-naming-conventions)
- [Stages and Collection Scope](#stages-and-collection-scope)
- [Three Parsing Tools](#three-parsing-tools)
- [Real IBEX Example](#real-ibex-example)
- [Data Cleaning, Annotation, and Samples](#data-cleaning-annotation-and-samples)
- [References](#references)


## Motivation
Digital IC design produces large volumes of configurations, logs, reports, and design databases. Using these archives in agentic EDA requires knowing which design state each record describes, what information was available when an action was proposed, what the execution framework actually changed and how the resulting design was evaluated.
Drawing on [METRICS4ML](https://github.com/ieee-ceda-datc/datc-rdf-Metrics4ML) and [CircuitNet](https://circuitnet.github.io/), METRICS3.1 defines what to retain, how to represent it and how to link records across tools and stages. Its goal is to make design-process and signoff data usable for training, evaluation, and iterative improvement of EDA agents. 

## Research Scope
The project studies two connected types of information:
- **Design data:** RTL, netlists, placement and routing databases, constraints, library references and verification reports.
- **Action records:** task requirements, planning and decisions, tool calls, parameter adjustments, design modifications, failure recovery and collaboration handoffs.
Design versions link these records, preserving the state before an action, the changes actually executed, and the subsequent state and verification results. This makes it possible to examine an operation in its original design context.

The specification addresses four questions:

| Question                                    | Requirement                                                                                                                                    |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **What should be stored?**                  | Identify the information agents need to make decisions, execute actions and learn from outcomes.                                               |
| **How should records be linked?**           | Define consistent semantics across tools and stages, connecting design versions, actions and results.                                          |
| **How can the data be trusted?**            | Preserve source evidence, establish comparison conditions, and prevent information leakage and unsupported attribution of outcomes to actions. |
| **How can its usefulness be demonstrated?** | Construct training and evaluation samples and measure their effects on task completion, design quality and execution efficiency.               |

## Decision-Oriented Design State Representation

The central research question is:

> **What small set of evidence should an agent receive to identify a design bottleneck, interpret an optimization result, and decide what to inspect next, while allowing every judgment to be checked against the original files?**

To address this question, METRICS3.1 adopts **Decision-Oriented Design State Representation**. Rather than treating archive size as the measure of useful information, it organizes task-relevant evidence into five layers:

| Layer                         | What It Contains                                                                                             | What It Helps the Agent Understand                                                         |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **Global metrics**            | A small set of design-level summaries, such as WNS, TNS, power, area and wirelength                          | How the design performs at the current stage and which overall objectives remain unmet     |
| **Statistical distributions** | The distribution of a measurement across objects, such as endpoint slack, net fanout or cell categories      | Whether a problem is widespread or concentrated in a small subset of objects               |
| **Spatial features**          | Values and objects mapped to layout coordinates, such as density maps, congestion maps and hotspot locations | Where a problem occurs and how affected objects are positioned relative to one another     |
| **Critical objects**          | Selected paths, nets, instances, or regions, with identifiers, relevant attributes and selection criteria    | Which objects deserve individual inspection and what evidence supports their selection     |
| **Actions and outcomes**      | An actual modification linked to its starting state, execution record and subsequent observations            | What changed, what followed and what further evidence is needed to assess the modification |

These layers apply across synthesis, floorplanning, global placement, legalization, detailed placement, placement optimization, CTS, global routing, detailed routing, routing optimization, final evaluation and signoff checks.

The stage-specific collection plan is documented in `METRICS3.1_Stage_Data_Collection.xlsx`. 

## From Archived Evidence to Agent Samples

The representation is developed through four connected tasks:

| Task | What the Project Records or Produces |
|---|---|
| **Link a real operation to its evidence** | Connect inputs, configurations, runs, design states, and results through seven JSON files: `task.json`, `snapshots.json`, `steps.json`, `runs.json`, `evaluations.json`, `artifacts.json`, and `features.json`. |
| **Clean records and construct agent samples** | Resolve identities, units, missing values, and inconsistent records, then assemble model inputs, target actions, and feedback. Preserve the distinction between information available before a decision and results observed afterward. |
| **Annotate actors, decisions, and feedback** | Distinguish human, agent, and flow roles; separate proposals from execution; retain publicly provided plans, rationales, expert advice, and supporting evidence. Labels include their generation method and review status. |
| **Extract and represent relevant structure** | Select task-relevant paths, nets, instances, or regions and represent them as numerical features, text, graphs, or physical information. Preserve object IDs and evidence references so that an agent's interpretation can be checked. |

For example, a timing-repair sample should identify the starting design state and relevant path evidence, record the proposed and executed changes separately, and link the resulting measurements to their evaluation conditions. 

## Intended Deliverables

The project targets three deliverables:
1. **A versioned data feedback specification.** Starting from the seven JSON record types, define stages, required records, structural representations, storage at different levels of detail, expert-advice records, annotation rules, and error handling. Explicitly distinguish proposals and execution by humans, agents, and the flow.
2. **An open dataset.** Release cleaned, traceable experimental records and reviewed samples for subsequent model training and evaluation, with documented provenance, usage permissions, and data splits.
3. **Three parsing tools:** an **action collector**, a **feature extractor**, and a **sample builder**. Together, they organize numerical, textual, graph, and physical information into the standard records and downstream samples. Automatic generation and refinement of parser scripts is a development goal.
The following sections describe the current implementation and its limits. The exchange format is **schema v0.1, a draft**. METRICS3.1 is this project's research name, not an official successor standard released by IEEE CEDA. Current data packages remain internal, and planned capabilities should not be interpreted as completed functionality.


## Repository Structure

```
METRICS3.1/
├── README.md
├── METRICS3.1_Stage_Data_Collection.xlsx
├── stages.json
├── labels.json
│
├── examples/                       # Example of data standard
│   ├── task.json
│   ├── snapshots.json
│   ├── steps.json
│   ├── runs.json
│   ├── evaluations.json
│   ├── artifacts.json
│   ├── features.json
│   └── Cleaning_Annotation.json
│
└── datasets/                       # Model training data
    │
    ├── diagnosis/                  # Diagnostic Q&A
    │   ├── README.md
    │   ├── SHA256SUMS
    │   ├── observed/
    │   │   ├── train.jsonl         # 576 items
    │   │   └── valid.jsonl         # 96 items
    │   ├── augmented/
    │   │   ├── train.jsonl         # 216 items
    │   │   └── valid.jsonl         # 36 items
    │   └── metadata/               # Enhance sample sources
    │
    └── operations/                 # Design operation decision-making
        ├── README.md
        ├── SHA256SUMS
        ├── v02_parameters/
        │   ├── sft.jsonl
        │   └── dpo.jsonl
        ├── v03_parameters/
        │   ├── sft.jsonl
        │   └── dpo.jsonl
        └── v03_choice/
            ├── sft.jsonl
            └── dpo.jsonl
```

## METRICS3.1 Architecture

```
METRICS3.1/
├── schema/v0.1/                          # Specification: fields, stages, metrics, units, and labels
├── tools/                               # Three tools shared across designs
│   ├── collect_actions/                 # Action collector
│   ├── extract_features/                # Feature extractor
│   └── build_samples/                   # Sample builder
│
├── data/<platform>/<design>/<campaign>/
│   ├── manifest.json                    # Entry point for this data package
│   │
│   ├── evidence/a2orfo/                 # Source evidence with original A2-ORFO filenames and hierarchy
│   │   ├── campaign_manifest.json
│   │   ├── result_dump_1/
│   │   ├── result_dump_2/
│   │   ├── ...
│   │   └── result_dump_25/
│   │
│   ├── records/                         # Seven standard JSON files for this campaign
│   │   ├── task.json                    # Optimization objectives, budget, and evaluation conditions
│   │   ├── snapshots.json               # Candidate design states at specific stages
│   │   ├── steps.json                   # Proposers, executors, inheritance, and modifications
│   │   ├── runs.json                    # Inputs, outputs, and status of tool executions and retries
│   │   ├── evaluations.json             # Evaluations linked to runs, snapshots, and analysis views
│   │   ├── artifacts.json               # Source file locations, hashes, provenance, permissions, and availability
│   │   └── features.json                # Feature definitions, associated snapshots, and storage references
│   │
│   ├── derived/                         # Data cleaned or extracted from source evidence
│   │   ├── metrics.parquet              # Stage metrics, units, validity status, and evidence references
│   │   ├── paths/                       # Timing paths, pin sequences, and incremental delays
│   │   ├── graphs/                      # Local node and edge tables when netlists are available
│   │   └── maps/                        # Spatial arrays for density, congestion, etc., when layout data are available
│   │
│   ├── annotations/labels.jsonl         # Labels for runs, actions, or evaluations, with supporting evidence
│   │
│   ├── samples/
│   │   ├── decision.jsonl               # Decision-time inputs, historical actions, and post-execution feedback
│   │   └── diagnosis.jsonl              # Post-evaluation diagnostic questions and reference answers
│   │
│   └── quality/import_issues.jsonl      # Missing data, parsing failures, identity conflicts, and other issues
│
└── releases/<version>/                  # Release file lists, dataset splits, licenses, and checksums
```

Feature directories contain data only when the corresponding extraction has produced results. A directory's existence does not establish collection coverage. Since `evidence/a2orfo/` depends on a local source directory, copying a package also requires handling its source files and symlink.

## Seven Record Types and Naming Conventions

`task.json` contains a JSON object and the other six files contain JSON arrays. When reading older descriptions of units and views, also consult the latter document and the actual package fields. Supporting documents are currently primarily in Chinese.

| File | Contents and Main Fields | Relationships |
|---|---|---|
| `task.json` | Design, platform, objective, budget, and evaluation views | `task_id` corresponds to the source `campaign_id` |
| `snapshots.json` | Observed design state, candidate identity, checkpoint references, and availability | `snapshot_id`, `candidate_id`, `run_id` |
| `steps.json` | Source, replaced, and new candidates; proposals; old/new parameter values; executor; evidence | `step_id`, `input_snapshot_id`, `proposal_step_ids` |
| `runs.json` | Round, slot, raw stage, status provenance, and exit code | `run_id`, `candidate_id`, `raw_stage` |
| `evaluations.json` | Evaluated run and snapshot, per-metric views, and acceptance status | `evaluation_id`, `run_id`, `snapshot_id`, `metric_views` |
| `artifacts.json` | Source file path, content hash, availability, and permission-provenance marker | `artifact_id`, referenced through `evidence_refs` |
| `features.json` | Feature type, associated state, payload files, and textual description | `feature_id`, `snapshot_id`, `payload`, and related fields |

### Identity and Evidence
- **`slot_id`** identifies a scheduling position within a round. Replacing a candidate in the same slot must change the candidate identity.
- **`candidate_id`** identifies a candidate configuration/design. The current format uses a campaign prefix to separate experiments. It remains `null` when evidence is insufficient.
- **`run_id`** currently follows `campaign:iteration:slot:raw_stage` and identifies an archived observation. A record with `record_kind=archived_observation` does not establish a separate process invocation. Retries whose records were overwritten cannot be reconstructed from this ID.
- **`snapshot_id`** identifies an observed design state. Ordinary stage records use `run_id:snapshot`; inheritance sources have separate snapshots. A snapshot record does not establish that an ODB file was archived or can be restored.
- **`step_id`** identifies an action or proposal. Source, replaced, and new candidates are recorded separately rather than represented by their slot numbers.
- **`view_id`** identifies evaluation conditions. Metrics in one aggregate record may use different views; consult `metric_views` and each metric row's `view_id`.
- **`artifact_id`** identifies a file-index entry, whereas `sha256` is the file-content hash. Evidence locations use JSON Pointers or one-based, inclusive line ranges.

Source file paths in `artifacts.json` are relative to `evidence/a2orfo/`. Derived file paths, including feature `payload` fields, are relative to the package root. Large files are referenced through the index rather than duplicated in individual records.

### Metrics and Units
Metric keys from raw stage JSON files are preserved, including keys such as `timing__setup__tns` and their stage prefixes. A2-ORFO aggregate keys such as `tns`, `TNS_EVAL`, `power`, and `wl` are also retained. Measurements with different definitions are not merged merely because they appear similar.

The principal fields in `derived/metrics.parquet` are:

| Fields | Meaning |
|---|---|
| `run_id`, `snapshot_id`, `evaluation_id` | Associated observation, state, and evaluation |
| `stage`, `view_id`, `metric` | Stage, evaluation conditions, and metric name |
| `value`, `unit` | Parsed value and unit |
| `raw_value`, `raw_unit`, `scale` | Original value, original unit, and conversion factor |
| `status` | Whether a numerical value could be read; `valid` does not mean constraints are met |
| `unit_status`, `unit_basis_json` | Unit evidence and its verification level |
| `comparison_status`, `analysis_context_id` | Comparison eligibility and analysis context |
| `evidence_json` | Source file reference and location |

Under the declared conventions of these experiments, ASAP7 aggregate timing values are converted from ps to ns with a factor of 0.001; Nangate45 aggregate timing values are interpreted as ns. This rule must not be applied automatically to all tool metrics, power values, or other technologies. Substage metrics are interpreted individually using exact tool revisions and report evidence. Unconfirmed units remain unknown. WS and WNS, and HPWL and actual routed wirelength, are treated separately.

Missing values use `null` with a status explanation, never a fabricated zero. TNS retains its sign; `TNS_EVAL` is stored separately as an objective quantity. Even with a known unit, a record may remain `blocked_incomplete_analysis_context` if its analysis conditions are incomplete.

## Stages and Collection Scope

The original filename prefix is retained in `raw_stage`. [stages.json](stages.json) maps it to a canonical stage. The table below describes input sources and the information to preserve.

| Raw Substage or Evidence | Canonical `stage` | Collection Scope |
|---|---|---|
| `1_1_yosys_canonicalize`, `1_2_yosys` | `synthesis` | Synthesis logs, versions, timing, and resource usage; synthesis statistics require actual statistics tables |
| `2_1_floorplan`, `2_2_floorplan_macro`, `2_3_floorplan_tapcell`, `2_4_floorplan_pdn`, `3_2_place_iop` | `floorplan` | Substage metrics, constraints, and action evidence, preserving distinctions between macro placement, tapcell, PDN, and IO operations |
| `3_1_place_gp_skip_io`, `3_3_place_gp` | `global_placement` | Raw placement timing, area, wirelength, and associated logs |
| Separate legalization events/reports | `legalization` | Legality, displacement, and violations; no separate execution is inferred from a DP filename |
| `3_4_place_resized` | `placement_optimization` | Post-optimization metrics and available cell-change information |
| `3_5_place_dp` | `detailed_placement` | Detailed-placement reports and metrics |
| `4_1_cts` | `cts` | Clock, timing, and area metrics, plus CTS parameters that can be checked against evidence |
| `5_1_grt` | `global_routing` | Global-routing metrics, wirelength, and repair operations recorded in reports |
| `5_2_route` | `detailed_routing` | Detailed-routing results, including reported violations and wirelength |
| Separate routing-optimization events/reports | `routing_optimization` | Optimization actions and before/after results; no separate run is created without evidence |
| `5_3_fillcell`, `6_1_fill`, `6_1_merge` | `physical_finishing` | Evidence from fill, merge, and other finishing steps |
| `6_report` | `final_evaluation` | Final tool reports and cell-category counts and areas |
| `metrics_place/cts/final_iter<i>.json` | `place`, `cts`, `final` | Framework aggregates with `raw_stage=aggregate_*`, kept separate from tool substage reports |
| Separate STA, physical, IR/EM, and LEC check reports | `signoff_sta`, `signoff_physical`, `signoff_ir_em`, `signoff_lec` | Actual check scope, conditions, results, and evidence; no pass record is generated for unperformed or unarchived checks |

Collection requirements are organized into five information layers:

| Layer | Content and Storage | Purpose and Current Limits |
|---|---|---|
| Global metrics | `metrics.parquet`: timing, power, area, wirelength, etc. | Describe overall design status; definitions and views must be checked before comparison |
| Statistical distributions | `derived/distributions/`: currently reported cell-category counts and areas | Describe design composition; full endpoint-slack and layout-wide distributions are not yet available |
| Spatial features | `derived/maps/`: planned arrays with coordinate interpretation | Locate affected regions; extraction is pending, and density must not be treated as congestion |
| Critical objects | `derived/paths/`, `derived/graphs/`, and text | Inspect reported paths; sequence edges do not establish actual netlist connectivity |
| Actions and outcomes | `steps/runs/evaluations` and snapshot references | Trace modifications and subsequent observations; association alone does not establish causal benefit |

## Three Parsing Tools

The three tools share candidate identities and an evidence index. 

| Tool                                                    | Main Inputs                                                                                       | Processing                                                                                                                        | Outputs                                                                             |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [Action collector](tools/collect_actions/__init__.py)   | Lifecycle records, `lineage_iter<i>.json`, `drp_place/cts_iter<i>.json`, and explicit event files | Identify candidate inheritance and replacement, compute parameter changes, and record and link proposals and execution separately | `steps.json`, source snapshots, and candidate mappings used by subsequent stages    |
| [Feature extractor](tools/extract_features/__init__.py) | Substage `.json/.log` files, stage aggregates, and `eval_tns_final_run<j>.log`                    | Extract metrics, run observations, reported paths, and text; invoke cell-category and synthesis-log modules                       | `runs/snapshots/evaluations/features.json`, `metrics.parquet`, and derived features |
| [Sample builder](tools/build_samples/__init__.py)       | Structured actions, metrics, path features, and reference limits                                  | Apply explicit labeling rules and construct diagnostic questions and historical decision samples                                  | `annotations/labels.jsonl`, `samples/decision.jsonl`, and `samples/diagnosis.jsonl` |

The main program builds `task.json` from the campaign manifest, CP0 information, and related sources. The shared module registers `artifacts.json`. Some configuration, SDC, and prompt-template files are only indexed as evidence and selected fields receive additional checks. 


## Real IBEX Example

In ASAP7 / IBEX round 1, event `iter1:place:29->27` records inheritance of slot 29's placement state by slot 27, followed by parameter changes for subsequent stages. The following values come from the current data package rather than a simulated example.

| Parameter | Source Value | Framework-Reported Applied Value | Configuration Literal | Observed Tool-Command Value |
|---|---:|---:|---:|---:|
| `CTS_CLUSTER_DIAMETER` | 102 | 106 | 106 | 106 |
| `CTS_CLUSTER_SIZE` | 20 | 19 | 19 | 19 |
| `TNS_END_PERCENT` | 100 | 96 | 96 | 96 |

Selected fields from `steps.json`:

```json
{
  "step_id": "20260809_134956_seed42:1:inherit:place:0",
  "event_id": "iter1:place:29->27",
  "source_slot": 29,
  "target_slot": 27,
  "proposer_type": "unknown",
  "executor_type": "flow",
  "changes": {
    "CTS_CLUSTER_DIAMETER": {"old": 102.0, "new": 106.0},
    "CTS_CLUSTER_SIZE": {"old": 20.0, "new": 19.0},
    "TNS_END_PERCENT": {"old": 100.0, "new": 96.0}
  },
  "actual_model_input": null,
  "checkpoint_availability": "reference_only"
}
```

The full record also contains separate source, replaced, and new candidate IDs, per-parameter `parameter_verification`, and evidence locations. `observed_tool_command` means the parameter was observed in the relevant tool command; it does not mean the complete execution environment has been reconstructed.

The candidate's final aggregate has `run_id=20260809_134956_seed42:1:27:aggregate_final`:

| `metric` | Raw Value | Output Value | Unit | Interpretation |
|---|---:|---:|---|---|
| `tns` | −399736.0 | −399.736 | ns | Converted from declared ps to ns; TNS remains negative |
| `TNS_EVAL` | 399736.0 | 399.736 | ns | Objective quantity retained separately |
| `power` | 0.0354 | 0.0354 | W | Interpreted using the project's power-evaluation convention |
| `wl` | 78791.0 | 78791.0 | um | Unit explicitly reported; associated with the routing view |


## Data Cleaning, Annotation, and Samples

Data cleaning addresses identity, format, units, duplicate sources, and missing information. Annotation assigns a judgment to a specific object using an explicit rule. Source evidence, cleaned records, labels, and samples are stored separately; labels do not overwrite source facts.

### Humans, Agents, and the Flow

Proposers and executors are recorded separately. Historical `lineage` records establish that the framework reported copying checkpoints and applying parameters, so the executor is `flow`.

Each round can provide explicit events in `metrics31_events.jsonl`, using `actor_type=human/agent/flow` and `event_type=proposal/execution/expert_advice`. Engineering advice should preserve the original wording, applicable conditions, suggested action, adoption status, and validation evidence. 

Online collection needs to capture the actual messages, retrieved content, and input versions before a model call; proposals and publicly provided rationale after the response; and configurations, commands, outputs, exit codes, and failure artifacts around execution. **These hooks have not yet been integrated into the existing execution framework.** Historical prompt templates cannot substitute for actual model inputs, and plans must not be reconstructed retrospectively from outcomes.

### Labels and Training Eligibility

Current label definitions are in [labels.json](labels.json). Subsequently, labels can be added according to the actual situation

| Rule or Sample             | Current Content                                                                                  | Usage Limits                                                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `largest_report_increment` | Identify the observation with the largest increment in a supplied report path                    | Applies only to that path; it does not identify the largest delay in the full design or establish a violation's root cause                                       |
| `final_checks`             | Check power against the reference limit in `power_base.txt` and whether negative TNS is reported | The reference limit does not automatically replace the task budget; negative TNS is not a complete signoff assessment                                            |
| `decision`                 | Source-candidate parameters, actual modifications, and operation-status feedback                 | Marked `historical_reconstruction` and `requires_review`; actual model inputs are missing, and the full pre-decision state and final feedback are not yet linked |
| `diagnosis`                | Questions, answers, and label references for paths or evaluation results                         | Results are available after evaluation and must not appear as inputs to an earlier decision                                                                      |

Annotations record `target_type/target_id`, `label_schema_id/version`, `label_value`, generation method, rule version, evidence, review status and availability. 


## References

- [Metrics4ML repository](https://github.com/ieee-ceda-datc/datc-rdf-Metrics4ML): reference for this README's organization and stage-metric recording.
- J. Jung, A. B. Kahng, S. Kim and R. Varadarajan. [METRICS2.1 and Flow Tuning in the IEEE CEDA Robust Design Flow and OpenROAD](https://vlsicad.ucsd.edu/Publications/Conferences/388/c388.pdf). ICCAD, 2021.
- [CircuitNet](https://circuitnet.github.io/): reference for design features, prediction datasets, and evaluation tasks.
- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) and [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts): tool and flow context for the current data.


