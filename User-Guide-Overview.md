# Dynamic Plugins Overlay Repository - User Guide

This guide covers the essential workflows for using the **rhdh-plugin-export-overlays** repository to export, maintain, and publish dynamic plugins for Backstage-based platforms.

## Table of Contents

| Document | Description |
|----------|-------------|
| [[Getting-Started|01 - Getting Started]] | Core concepts, repository structure, and prerequisites |
| [[Export-Tools|02 - Export Tools]] | Using the dynamic plugins export tools and CLI |
| [[Plugin-Owner-Guide|03 - Plugin Owner Responsibilities]] | Ownership model and maintenance obligations |
| [[Metadata-Synchronization|04 - Metadata Synchronization]] | Keeping source and overlay metadata in sync |
| [[Version-Updates|05 - Version Updates]] | Updating Backstage target/minimum versions |
| [[Patch-Management|06 - Patch Management]] | Creating, updating, and retiring patches |

---

## Quick Reference

### Key Repository Files

| Path | Purpose |
|------|---------|
| `versions.json` | Target Backstage version, Node version, CLI version |
| `plugins-regexps` | Auto-discovery scope patterns |
| `workspaces/[name]/source.json` | Source repo URL, ref, and Backstage version |
| `workspaces/[name]/plugins-list.yaml` | Plugin paths and export arguments |
| `workspaces/[name]/metadata/*.yaml` | Package entity definitions |
| `workspaces/[name]/patches/*.patch` | Unified diff patches |
| `workspaces/[name]/plugins/[plugin]/` | Plugin-specific overlays |

### Common Workflows

| Task | Start Here |
|------|-----------|
| Add a new plugin | [[01-getting-started|01 - Getting Started]] |
| Update plugin version | [[Version-Updates|05 - Version Updates]] |
| Fix build failure | [[02-export-tools|02 - Export Tools]] |
| Sync metadata | [[Metadata-Synchronization|04 - Metadata Synchronization]] |
| Create/update a patch | [[Patch-Management|06 - Patch Management]] |

---

## Current Versions

| Component | Version |
|-----------|---------|
| Backstage | `1.45.3` |
| Node.js | `22.19.0` |
| CLI | `@red-hat-developer-hub/cli@1.9.1` |

> 🔄 *Auto-generated when synced to wiki*

---

## Prerequisites

- **Git** with access to this repository
- **Node.js** version `22.19.0` (or as specified in `versions.json`)
- **GitHub CLI** (`gh`) for workflow triggers
- Basic understanding of Backstage plugin architecture
