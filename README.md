# Project KITE

## Overview

**Project KITE** is a collaborative research and feasibility project commissioned by the **Victoria and Albert Museum (V&A)** from **Edge Hill University (EHU)**, within the V&A's UKRI Creative Content Exchange (CCE) Early Adopters activity.

* **Contractual Status:** EHU is a V&A contractor, not a direct party to the underlying UKRI grant.
* **Timeline:** Project work runs to **30 April 2027**.
* **Scope Boundary:** The project is *not* a commitment to deliver a production collection-management system or replace authoritative catalogue metadata.

---

## Core Hypothesis

The core hypothesis is that an **Institutional Knowledge Layer (IKL)**, separate from underlying vision-language models (VLMs), can turn machine observations into traceable, institutionally appropriate, complementary discovery metadata.

The knowledge layer must remain maintainable as terminology and curator practice change, without requiring repeated VLM retraining. A container-based demonstrator will connect image analysis, institutional knowledge, human review, and export.

---

## Technical Boundaries & Work Packages

* **WP2:** Establishes what additional metadata is useful and creates a repeatable candidate-generation / evaluation baseline.
* **WP3:** Owns knowledge representation, terminology reconciliation, institutional guidance, and evidence-aware suggestion.
* **WP4:** Connects WP2 and WP3 into a curator-facing experimental workflow.
* **WP5:** Examines how approved changes can sustainably feed back into the IKL.

> **Most Important Technical Boundary:** The same AAT candidate and JSON interfaces span WP2, WP3, and WP4; they should be implemented **once**, not as incompatible parallel pipelines.

---

## Research Questions

* **RQ1:** How suitable are copyright-permissive vision-language models for generating complementary discovery metadata for museum collections?
* **RQ2:** Can a model-agnostic IKL improve the quality, consistency, and institutional alignment of AI-generated discovery metadata?
* **RQ3:** Can institutional knowledge evolve independently of foundation models to provide a sustainable approach to AI-assisted metadata generation?
* **RQ4:** How can human expertise and AI be effectively integrated into museum metadata-generation workflows?
