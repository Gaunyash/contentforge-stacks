# Content Forge (Stacks)

**Open educational provenance protocol for Stacks**

Verifiable authorship • Creator credentials • On-chain proof of educational contributions

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stacks](https://img.shields.io/badge/Blockchain-Stacks-5546FF)](https://stacks.co)
[![Clarity](https://img.shields.io/badge/Smart%20Contracts-Clarity-orange)](https://clarity-lang.org)

---

## Overview

Content Forge is an open protocol on Stacks that allows educators, researchers, and content creators to:

- Register educational content with verifiable authorship
- Issue and hold creator credentials
- Prove contribution history on-chain
- Anchor educational work to Bitcoin via Stacks

The goal is to create durable, censorship-resistant records of educational and creative contributions that can be referenced, credited, and built upon.

## Why This Matters

Most educational and creator content lives on platforms that:
- Can change or remove attribution
- Do not provide durable proof of authorship
- Lack portable credentials across platforms

Content Forge moves core provenance and credential data onto Stacks so that authorship and contribution history become public goods anchored to Bitcoin.

## Core Concepts

### 1. Content Registry
Creators register content by submitting a content hash + metadata URI. The registration is permanently linked to their Stacks principal and timestamped on-chain.

### 2. Creator Credentials
A simple on-chain credential system that can represent roles such as educator, researcher, contributor, or curator. Credentials can be issued by trusted entities or future DAO governance.

### 3. Provenance Trail
Every registered piece of content creates a public, queryable record that can be used for attribution, reputation, and future incentive mechanisms.

## Current Status

**Phase 0 – Foundation (In Progress)**

- [x] Repository structure & vision
- [ ] Core Clarity contracts (Content Registry)
- [ ] Basic creator credential contract
- [ ] Minimal frontend demo (wallet connection + registration)
- [ ] Testnet deployment

## Architecture (High Level)