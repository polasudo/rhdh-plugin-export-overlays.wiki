# Workspace Status Reports

This repository publishes regularly generated workspace status pages for merged content on `main` and each maintained `release-*` branch. There is one generated status page per branch.

## Available Branch Reports

- [`main`](main)

## What These Reports Contain

- A **last updated** timestamp for the generated report
- The **total workspaces** count for that branch snapshot
- A **Workspace Overview** table that summarizes each workspace
- Searchable details for each workspace, including workspace name, source repository and ref, Backstage version, plugin package/version details, and visual warnings/markers (for example version override warnings and metadata status indicators)

## How to Use These Pages

- Start with the branch that matches your target deployment line (for example `main` or `release-1.9`)
- Use your browser search to quickly locate a workspace by name or package
- Compare source repo/ref and Backstage version data when validating updates or troubleshooting exports
- Check markers and warnings to spot metadata gaps, overlays/patch usage, and version overrides
