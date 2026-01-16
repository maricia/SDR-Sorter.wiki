# Sorting Logic Overview

SDR Sorter uses deterministic, rule-based logic to classify files.

## Classification Inputs

- File name patterns
- Known assessment keywords
- Workflow selection (ODS vs TestHound)
- Special identifiers such as:
  - EOC
  - ALT
  - TELPAS
  - ProductionExaminee

## Assessment Categories

Depending on workflow, files may be routed into:
- STAAR 3–8 & Alt
- STAAR EOC & EOC Alt
- TELPAS
- TELPAS Alt
- Unsorted

## Why Rule-Based Logic?

- Predictable results
- Auditable decisions
- Easier to maintain than heuristic models
- Safer for high-stakes data workflows
