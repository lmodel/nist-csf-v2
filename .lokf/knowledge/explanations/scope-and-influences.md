---
type: Explanation
id: https://w3id.org/lmodel/nist-csf-v2/knowledge/explanations/scope-and-influences
genre: explanation
title: Scope, influences and mappings
description: "What the schema renders and what it leaves out: the CSF 2.0 of CSWP 29, with lmodel/slsa's PyPI-naming convention as its only outside influence. It maps its classes to lmodel/oscal's, as NIST's catalog renders them, keeps the withdrawn CSF 1.1 elements and the first-party and third-party risk marking as the catalog states them, and models neither the Informative References, the Profiles and Tiers nor the community profiles."
resource: README.md
about:
  - https://w3id.org/lmodel/nist-csf-v2/knowledge/datasets/nist-csf-v2-linkml-schema
sources:
  - id: readme.md
    resource: README.md
    title: the Mappings section
  - id: changelog.md
    resource: CHANGELOG.md
    title: the 0.1.0 Changed and Removed entries
  - id: about.md
    resource: docs/about.md
    title: the section on what is left out
  - id: pyproject.toml
    resource: pyproject.toml
    title: the PyPI package name comment
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:28:57Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T09:07:28Z"
---

# Scope, influences and mappings

The schema renders one publication, CSWP 29, at one edition, the CSF 2.0. `pyproject.toml` names the PyPI package `nist-csf-v2-linkml` after lmodel/slsa's `slsa-linkml`, so that the package name says what the project holds; the import package stays `nist_csf_v2`.[^pyproject.toml]

## Why the CSF's own elements

The schema models the function, the category, the subcategory and the implementation example, which [the glossary](../glossary/index.md) defines. It keeps the CSF 1.1 categories and subcategories that CSF 2.0 withdrew as NIST's catalog states them: with a status and, where NIST recorded it, where each moved or what incorporated it. It also carries the first-party and third-party risk marking that the catalog gives most CSF 2.0 subcategories, which CSWP 29 does not carry; NIST publishes it beside the Core, as it publishes the implementation examples.[^about.md] The changelog says that it replaced classes copied from the shape of an OSCAL catalog. Those classes shared names with LOKF's and lmodel/oscal's, and their `class_uri: linkml:Any` let a catalog with any keys validate.[^changelog.md] NIST's catalog in OSCAL stays in the repository as the upstream copy that the tests read.

## Mappings

The README says that the schema crosses to one vocabulary and borrows from none.[^readme.md] NIST's catalog renders the framework as an OSCAL catalog, a function as a group, a category and a subcategory as controls, and an example as a part, so each class names its lmodel/oscal counterpart in `broad_mappings`. The OSCAL class is the more general one. The schema names no mapping to SP 800-53, SP 800-171, the CIS Controls or any other document: NIST publishes those relations as Informative References. The changelog says that the schema-level mappings to the CIS Controls were removed, because an analogy between CSF functions and CIS controls is not an authority.

## Not modelled here

- the Informative References NIST publishes through its National Online Informative References program and its reference tool, which the OSCAL catalog does not carry;
- the CSF Tiers of Appendix B, the Organizational Profiles of Section 3, the community profiles and the Quick Start Guides;
- the publication's prose outside the Core.[^about.md]

[^readme.md]: README.md, the Mappings section
[^pyproject.toml]: pyproject.toml, the PyPI package name comment
[^changelog.md]: CHANGELOG.md, the 0.1.0 Changed and Removed entries
[^about.md]: docs/about.md, What is left out
