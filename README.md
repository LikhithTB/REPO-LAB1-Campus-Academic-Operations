# Lab 1 – Requirements Engineering & UML Use-Case Modelling

**Course:** Software Engineering
**Problem Statement #04:** Student Project Portfolio & Showcase App

## Overview

This repo contains the Lab 1 deliverables for the given scenario: a centralized
showcase for annual project expos where student teams submit their projects,
panel judges grade them using digital rubrics, and the public votes with
anti-sybil protections in place.

**Actors:** Student Team, Panel Judge, Public Voter

## Contents

| File | Description |
|---|---|
| `Requirements_Table.docx` | 5 functional requirements (FR-001–FR-005) and 2 non-functional requirements (NFR-001–NFR-002), each with ID, type, description, priority, acceptance criteria, and rationale |
| `UseCase_Diagram.pdf` | UML use-case diagram with all actors, primary use cases, and `<<include>>` / `<<extend>>` relationships |
| `UseCase_Flow_CastPublicVote.docx` | One-page use-case flow for "Cast Public Vote", covering preconditions, postconditions, main success scenario, and one alternate flow |

## Use Cases Modelled

- UC-01 Create Showcase Profile → includes UC-02 Validate Repository URL
- UC-03 Grade Project via Digital Rubric → extended by UC-04 Flag Project for Manual Review
- UC-05 Cast Public Vote → includes UC-06 Verify Voter Identity (OTP)
- UC-07 View Real-Time Leaderboard
