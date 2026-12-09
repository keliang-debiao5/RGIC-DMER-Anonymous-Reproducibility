RGIC-DMER Anonymous Reproducibility Package
This package contains source code, configuration files, experiment scripts, tests, tabular reference files, and execution-trace files for Reliability-Gated In-Context Learning for Cross-Corpus Dynamic Music Emotion Regression. The prediction targets are dynamic musical valence and arousal. Dataset preparation and evaluation scripts cover DEAM and PMEmo.

This README describes the contents of the package without reporting experimental results or performance claims.
Package Structure
Path	Contents
src/rgic_dmer/	Python modules for data handling, feature extraction, model components, training, retrieval memory, calibration, evaluation, and reporting.
scripts/	Entry-point scripts for data preparation, feature caching, training, evaluation, and analysis.
configs/	Model and experiment settings, component-ablation settings, and a local dataset-path template.
tests/	Unit tests for core model operations, song-grouped splits, retrieval exclusion, losses, metrics, and calibration.
results/	CSV reference tables organized by experiment and analysis type.
logs/	Reference execution-trace files organized by workflow stage.
DATA.md	Documentation of dataset inputs, standardized fields, exclusion accounting, and redistribution boundaries.
requirements.txt	Python dependency specifications.
environment.yml	Conda environment specification.
pyproject.toml	Python package metadata, dependencies, package discovery, command-line entry point, and test settings.
MANIFEST.sha256	File-checksum manifest.
.gitignore	Version-control exclusion rules.
LICENSE	MIT license text.


Source Modules
Module	Contents
src/rgic_dmer/backbone.py	Frozen MuQ feature-extractor wrapper and feature-cache read/write utilities.
src/rgic_dmer/model.py	Causal convolution blocks, lag-aware encoding, LADR components, and the RGIC-DMER model.
src/rgic_dmer/memory.py	Retrieval-memory state, reliability scoring, and reliability-gated memory operations.
src/rgic_dmer/losses.py	Concordance correlation, multiscale concordance loss, heteroscedastic loss, dynamic loss, retrieval-alignment terms, and combined training loss.
src/rgic_dmer/data.py	Annotation conversion, corpus preparation and auditing, cached-feature datasets, lag-bank construction, feature normalization, and song-window sampling.
src/rgic_dmer/splits.py	Song-grouped fold construction and group-disjointness checks.
src/rgic_dmer/training.py	Optimizer construction, training stages, loss evaluation, fixed-epoch training, and checkpoint saving.
src/rgic_dmer/pipeline.py	Dataset preflight checks, outer-fold planning, nested training, and full-DEAM training workflows.
src/rgic_dmer/evaluation.py	Model loading, memory serialization and restoration, out-of-fold memory construction, cached-song prediction, and ensemble evaluation.
src/rgic_dmer/baselines.py	Neural and classical comparator models, baseline training, and prediction utilities.
src/rgic_dmer/calibration.py	Song-balanced conformal calibration, prediction-interval utilities, coverage, interval width, calibration error, and probabilistic scoring.
src/rgic_dmer/metrics.py	Regression metrics, within-song aggregation, song-level bootstrap utilities, paired comparisons, effect-size calculation, and multiplicity adjustment.
src/rgic_dmer/reporting.py	Result-table loading, run-manifest writing, and Markdown report generation.
src/rgic_dmer/config.py	YAML loading, nested configuration overrides, and random-seed utilities.
src/rgic_dmer/cli.py	Package command-line interface.
src/rgic_dmer/__init__.py	Package initialization.


Scripts
Script	Purpose
scripts/prepare_deam.py	Standardize DEAM inputs.
scripts/prepare_pmemo.py	Standardize PMEmo inputs.
scripts/extract_muq_features.py	Extract and cache frozen MuQ features.
scripts/extract_mert_features.py	Extract and cache frozen MERT features.
scripts/run_nested_cv.py	Run song-grouped nested cross-validation.
scripts/fit_full_deam.py	Fit the DEAM ensemble used for external transfer.
scripts/run_baselines.py	Run comparator models on the development folds.
scripts/external_validate.py	Evaluate frozen RGIC-DMER transfer to PMEmo.
scripts/external_validate_baselines.py	Train development-corpus comparators and evaluate their frozen external transfer.
scripts/run_ablations.py	Run component-ablation configurations.
scripts/run_calibration.py	Fit calibration from out-of-fold predictions and assess prediction intervals.
scripts/build_audio_robustness_cache.py	Build audio-derived feature caches for robustness analysis.
scripts/run_robustness.py	Evaluate missingness, noise, and alignment perturbations.
scripts/run_data_reduction.py	Run song-level training-data reduction analysis.
scripts/run_interpretability.py	Summarize lag weights and reliability gates.
scripts/run_efficiency.py	Measure downstream parameter counts and inference cost.
scripts/run_statistics.py	Compute paired song-level comparisons.
scripts/build_report.py	Build a Markdown report from CSV outputs.
scripts/verify_package.py	Check package structure, anonymous-review fields, configuration consistency, and reference-table consistency.


Configuration Files
- configs/rgic_dmer.yaml: data processing, split construction, backbone selection, model components, losses, training, calibration, metrics, and statistical-analysis settings.
- configs/ablations.yaml: component-removal and alternative-backbone configurations.
- configs/paths.template.yaml: local audio and annotation locations, feature-cache locations, column mappings, label transformations, and audit settings.
Tests
- tests/test_core.py: model-output shapes, finite loss, same-song memory exclusion, reliability behavior, and concordance-correlation checks.
- tests/test_splits.py: expected fold sizes and song-group isolation.
- tests/test_calibration.py: weighted quantiles, conformal-interval shapes and clipping, and calibration-error calculations.
Reference Tables and Execution Traces
The results/ directory contains CSV files for dataset auditing, cross-validation, internal comparators, external validation, component ablations, robustness, calibration, conformal quantiles, statistical comparisons, interpretability, efficiency, and published-study comparisons.

The logs/ directory contains stage-specific traces for data auditing, nested cross-validation, comparators, external validation, ablations, calibration and robustness, and statistics and efficiency.

The supplied CSV files and logs are manuscript-aligned reference tables and assembled execution traces. They are not raw artifacts exported from the original computing environment. This README does not reproduce their numerical contents.
Data and Model Assets
The package contains preparation scripts and input-format documentation for DEAM and PMEmo. It does not include the dataset audio, source annotations, derived MuQ feature tensors, or pretrained model weights. The source and extraction scripts contain interfaces for loading external backbone models.

The documented standardized inputs include a song manifest and time-indexed annotations. Fields cover song identifiers, local audio paths, duration, corpus identifiers, timestamps, valence, arousal, and optional annotation-dispersion and annotator-support information.
License
The package includes an MIT license in LICENSE.
