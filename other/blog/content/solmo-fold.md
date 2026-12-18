# SoLMo-Fold: Recurrent Modeling for Protein Structure

**SoLMo-Fold** brings the SoLMo research direction into protein modeling. It explores how recurrent state-space architectures can be applied to biological sequences, with a focus on predicting pairwise residue distances.

Rather than treating protein sequences as ordinary text, SoLMo-Fold works with the relationships between amino-acid positions. Its output includes a **distogram**: a representation of predicted distances between pairs of residues.

The project is part of the broader FWKV effort to explore efficient alternatives to attention-based architectures across different domains.

---

## Architecture at a Glance

| Component | Specification |
| :--- | :--- |
| **Type** | Bidirectional diagonal recurrent SSM |
| **Parameter Count** | ~51 Million |
| **Domain** | Protein sequence modeling |
| **Primary Output** | Pairwise residue-distance predictions (distogram) |
| **Architecture Family** | SoLMo |
| **Inference Interface** | Protein Sequence Visualizer |

SoLMo-Fold uses a bidirectional recurrent design. Processing information in both directions gives the model access to sequence context from either side of a residue, which is useful when modeling relationships between positions that may be far apart in the original sequence.

---

## Why Protein Distograms?

A protein sequence is a one-dimensional chain of amino acids, but a folded protein occupies three-dimensional space.

Two residues that are far apart in the sequence can end up close together after folding. Capturing these long-range relationships is an important part of understanding protein structure.

A **distogram** represents this information as a pairwise distance matrix:

- Each axis corresponds to positions in the protein sequence.
- Each cell represents a predicted distance between two residues.
- The matrix is symmetric because the distance from residue A to residue B is the same as the distance from B to residue A.
- Patterns in the matrix reveal potential structural relationships that are not obvious from the sequence alone.

This gives us a useful intermediate representation for studying protein structure without treating the sequence as a conventional language-modeling problem.

---

## The Recurrent Approach

Traditional attention mechanisms compare tokens or positions against one another. This can become expensive as sequence length increases.

SoLMo-Fold instead explores a recurrent state-space approach.

Its diagonal recurrent core maintains compact state while processing sequence information. The bidirectional design allows information to flow from both the beginning and the end of the sequence.

This direction is particularly relevant to protein modeling: the structural role of a residue can depend on amino acids located far away in the primary sequence.

The goal is to investigate whether compact recurrent architectures can provide useful representations for these relationships without relying on a conventional self-attention stack.

---

## Exploring the Model

The easiest way to interact with SoLMo-Fold is through the Protein Sequence Visualizer.

The Space provides an interface for entering a protein sequence and inspecting the resulting visualization. It makes the model's output easier to explore without requiring users to set up the model locally.

**Resources:**

- [SoLMo-Fold on Hugging Face](https://huggingface.co/FWKV/SoLMo-Fold)
- [Protein Sequence Visualizer](https://huggingface.co/spaces/FWKV/Protein-Sequence-Visualizer)

---

## What This Model Is (and Isn't)

SoLMo-Fold is an exploration of recurrent sequence modeling for protein-related tasks. Its distogram output should not be confused with a complete experimentally validated protein structure.

A distance prediction is an intermediate structural representation. It does not, by itself, guarantee a physically valid three-dimensional structure or establish biological function.

The model is intended as a research-oriented step toward understanding how efficient recurrent architectures can represent relationships in biological sequences.

---

## The Bigger Picture

SoLMo-Fold is part of a broader question behind the FWKV project:

**How far can we take recurrent architectures beyond conventional language modeling?**

The same interest in compact state, efficient sequence processing, and alternatives to self-attention motivates experiments across language and other sequence-based domains.

Protein modeling is a particularly interesting test case because meaningful relationships can exist between positions separated by hundreds of residues.

SoLMo-Fold is one step in exploring that direction.

---

## Acknowledgements

Built by **FlameF0X** as part of the **FWKV Project**.
