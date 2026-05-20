# IK Foundations — NumPy & Pandas

**Week 0 · Python Data Stack Foundations**
Interview Kickstart — Applied Agentic AI Program

Author: **Lamonte Smith** · Milford, MI

---

## Overview

This repository contains the foundational NumPy and Pandas assignments from the Interview Kickstart Applied Agentic AI program, completed as the prerequisite groundwork before the agentic AI build track. Each solved problem is paired with a concise technical explanation written to reinforce the underlying mechanics rather than merely record an answer.

The two notebooks are sequenced deliberately. NumPy comes first because it is the numerical substrate beneath the entire AI/ML stack — the array, broadcasting, and view semantics it establishes are the same mechanics that govern tensor operations downstream. Pandas follows, layering labeled, heterogeneous tabular structures on top of that NumPy foundation.

## Contents

| Notebook | Focus | Topics |
|---|---|---|
| `01_numpy_foundations.ipynb` | Numerical computing | Array creation, broadcasting, views vs. copies, matrix vs. element-wise products, Boolean masking, reshaping, argmin/argmax, slicing semantics |
| `02_pandas_foundations.ipynb` | Tabular data | DataFrame construction, merge vs. concat, Boolean filtering, groupby split-apply-combine, multi-aggregation, label vs. positional indexing, vectorization vs. `.apply` |

## Why these foundations matter here

These primitives are not academic exercises in isolation — they are the working substrate for the technical domains this portfolio is built around: feature engineering and tensor preparation for AI/ML models, telemetry and log analysis in operational technology and cybersecurity contexts, sensor-fusion buffers in autonomous-vehicle pipelines, and the numerical handling of latency and signal data in wireless infrastructure work. Mastery of the array and DataFrame layer compounds directly into the depth required for everything that follows.

## Notes on the notebooks

- Both notebooks execute end-to-end on a clean kernel. The Pandas notebook includes an explicit imports cell at the top; the original solution assumed a pre-loaded session.
- The NumPy notebook corrects one source defect (an undefined variable in the even/odd-count exercise) so the notebook runs without interruption.
- Two explanation cells in the Pandas notebook deliberately flag analytical traps — product-of-sums versus sum-of-products in revenue computation, and the mixing of positional and label-based selection — as teaching points rather than silent corrections.

## Environment

- Python 3.13 · NumPy · Pandas
- Developed on macOS; notebooks authored and reviewed in Cursor against a project virtual environment.

---

*Part of an ongoing Interview Kickstart Applied Agentic AI portfolio. Foundations precede the agentic build track.*
