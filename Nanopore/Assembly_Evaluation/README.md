# Nanopore Assembly Evaluation

## Overview

This folder contains scripts used to evaluate and optimize Oxford Nanopore long-read genome assembly workflows.

Multiple polishing strategies were tested to improve Nanopore assembly accuracy, including:

- Racon polishing
- Medaka polishing
- Homopolisher correction
- Combined polishing approaches
- Additional Illumina-based correction using Polypolish and Pypolca

Following assembly and polishing, genome quality was assessed using contamination filtering (Kraken) and assembly evaluation metrics (CheckM).

# Workflow can refer to the Flowchart in the manuscript