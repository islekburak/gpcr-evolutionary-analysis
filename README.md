# Evolutionary Analysis of Frizzled Receptors (GPCR Family)

This repository contains performed computational analyses and bioinformatics workflows developed during my PhD research investigating the evolutionary divergence of the Frizzled receptor family within G protein-coupled receptors (GPCRs). And does not contain unpublished experimental datasets.

The study focuses on sequence conservation, phylogenetic relationships, and structural features of the FZD4/9/10 subfamily across the eukaryotic lineage.

## Methods

The analysis pipeline includes:

- Protein sequence retrieval from UniProt
- BLAST-based sequence mining
- Multiple sequence alignment using MAFFT
- Phylogenetic tree construction using RAxML
- Ortholog filtering using ete3
- Subfamily-specific residue detection using SPIAL
- Structural mapping using Phyre2

## Example Results

![Phylogenetic Tree](figures/figure2_phylogeny.png)

Phylogenetic reconstruction of the Frizzled receptor family across the eukaryotic lineage.

## Full Research Description

A full research-style description of the analysis, methods and results can be found here:

**[Full Research Overview](manuscript/frizzled4_evolutionary_analysis.md)**

## Repository Structure

- `scripts/` – bioinformatics pipeline scripts
- `alignments/` – multiple sequence alignments
- `trees/` – phylogenetic tree outputs
- `figures/` – visualizations generated from the analysis
- `manuscript/` – research-style documentation of the project

## Author

Burak Islek  
Bioinformatics / Biomedical Data Science
