# Modality-Dependent Memory Mechanisms in Cross-Modal Neuromorphic Computing

Effiong Blessing, Chiung-Yi Tseng, Somshubhra Roy, Junaid Rehman, Isaac Nkrumah

This repository contains the academic project page for the paper “Modality-Dependent Memory Mechanisms in Cross-Modal Neuromorphic Computing”. The site showcases the paper PDF, figures, abstract, and references.

## Overview

Memory-augmented spiking neural networks (SNNs) promise energy-efficient neuromorphic computing, yet their generalization across sensory modalities remains unexplored. We present the first comprehensive cross-modal ablation study of memory mechanisms in SNNs, evaluating Hopfield networks, Hierarchical Gated Recurrent Networks (HGRNs), and supervised contrastive learning (SCL) across visual (N-MNIST) and auditory (SHD) neuromorphic datasets.

Key findings:

- Modality dependence: Hopfield networks reach 97.68% on visual tasks but 76.15% on auditory tasks (−21.53 pp), showing strong modality-specific specialization.
- Balanced performance: SCL achieves 96.72% (visual) and 82.16% (audio), narrowing the cross-modal gap.
- Unified vs. parallel: Joint multi-modal HGRN attains 94.41% (visual) and 79.37% (audio), matching the average performance (88.78%) of parallel HGRN through single-model deployment.
- Biological plausibility: Engram analysis shows weak cross-modal alignment (0.038) and distinctive modality-specific representations.
- Efficiency: >97% sparsity and ~603× operation reduction vs. conventional ANNs.

## Links

- Project page: open `index.html` locally or host via GitHub Pages
- Paper (PDF): `static/pdfs/Modality_Dependent_Memory_Mechanisms_in_Cross_Modal_Neuromorphic_Computing_2026.pdf`
- Code repositories:
  - Cross-Modal Neuromorphic System: https://github.com/beffiong1/cross-modal-neuromorphic-system
  - Neuromorphic Memory SNN: https://github.com/beffiong1/Neuromorphic-memory-snn

## Contents

- Abstract section with a condensed summary
- Image carousel with figures (cross-modal analyses, engram visualizations, confusion matrices, efficiency, and architecture)
- Embedded PDF viewer for the full paper
- BibTeX citation and References section
