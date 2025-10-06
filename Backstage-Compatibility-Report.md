## Backstage-incompatible workspaces

Some workspaces have a backstage version (in sources or in their overlay folder) which is *__incompatible__* with the target Backstage version (`1.42.5`).
12 incompatible workspaces, 7 of which are mandatory:
| Folder | Backstage version | Mandatory | Info |
|--------|-------------------|-----------|-------|
| [workspaces/pagerduty-backend](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/pagerduty-backend) | 1.39.1 | :red_circle: |  |
| [workspaces/backstage](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/backstage) | 1.39.1 | :red_circle: |  |
| [workspaces/roadie-backstage-plugins](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/roadie-backstage-plugins) | 1.39.1 | :red_circle: | [BS Version History](https://github.com/RoadieHQ/roadie-backstage-plugins/commits/main/backstage.json) |
| [workspaces/rbac](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/rbac) | 1.39.0 | :red_circle: | [Automatic PR](https://github.com/polasudo/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__rbac) |
| [workspaces/gitlab](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/gitlab) | 1.39.1 | :red_circle: | [BS Version History](https://github.com/immobiliare/backstage-plugin-gitlab/commits/main/backstage.json) |
| [workspaces/scaffolder-backend-module-azure-repositories](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/scaffolder-backend-module-azure-repositories) | 1.39.1 | :red_circle: |  |
| [workspaces/pagerduty-frontend](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/pagerduty-frontend) | 1.39.1 | :red_circle: | [BS Version History](https://github.com/PagerDuty/backstage-plugin/commits/main/backstage.json) |
| [workspaces/apiconnect](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/apiconnect) | 1.39.1 | :white_circle: |  |
| [workspaces/dynatrace-dql](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/dynatrace-dql) | 1.39.1 | :white_circle: | [BS Version History](https://github.com/Dynatrace/backstage-plugin/commits/main/backstage.json) |
| [workspaces/acs](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/acs) | 1.39.1 | :white_circle: | [BS Version History](https://github.com/backstage/community-plugins/commits/main/workspaces/acs/backstage.json) |
| [workspaces/tech-insights](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/tech-insights) | 1.39.0 | :white_circle: | [BS Version History](https://github.com/backstage/community-plugins/commits/main/workspaces/tech-insights/backstage.json) |
| [workspaces/orchestrator](https://github.com/polasudo/rhdh-plugin-export-overlays/tree/main/workspaces/orchestrator) | 1.39.1 | :white_circle: | [Automatic PR](https://github.com/polasudo/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__orchestrator) |

### How to fix
You have 3 main options:
- *__Use the already-opened PR :__* For automatically-discovered workspaces, there might already be an automatically-opened PR that updates the commit to the target backstage version (`Automatic PR` link in column 4 above): just publish the plugins and test them from the PR by following the PR instructions.
- *__Manually update the workspace commit :__*
  - Find a newer commit, with a backstage version compatible with the target backstage version :__*
    - *__Backstage version history available__*: A `BS Version History` link might be available in column 4: in the workspace source repository, it points to the list of commits touching the `backstage.json` file. This would help you finding out whether this workspace has a commit that has been published for the target backstage version.
    - *__No info available__*: If no information is is provided in column 4, the `backstage.json` probably does not exist in workspace sources. You would have to look deeper into the newer commits of workspace sources, possibly in the low-level dependencies in the `package.json` files, to find out a commit with an underlying backstage version compatible with the target backstage version.
  - Then, in the overlay repository, update the `repo-ref` field of the `source.json` file to the new source commit, and remember to also change the `repo-backstage-version` field to the corresponding compatible backstage version.
- *__No compatible commit :__* If the workspace sources contain __*no compatible newer commit*__ ( == a commit that provides a `backstage.json` version compatible with the target backstage), but the current workspace commit is known to work with the target backstage version, then you can override the declared backstage version compatibility for this workspace commit in the overlay repository: add a `backstage.json` file at the root of the overlay workspace folder with the desired target backstage version, and remember to also change the `repo-backstage-version` field of the `source.json` file to the same target backstage version. This would require full testing of the workspace plugins on the target backstage though.
