# Source and implementation status

The repository README describes an intended JAWS script that inactivates Picture Smart AI for a given URL. However, the current repository tree contains the README, license, documentation configuration, and GitHub Pages workflow only. No JAWS script source file, installer, package, or version-specific implementation is present in the checked repository.

## What can currently be established

- The intended behavior is URL-scoped suppression/inactivation of Picture Smart AI.
- The README does not define the URL matching strategy.
- Supported JAWS versions, browser compatibility, script installation, configuration, and rollback behavior are not specified.
- There is currently no script artifact in this repository to install or test.

## Before this can be used

A usable release needs, at minimum:

1. The actual JAWS script source in the repository.
2. A documented installation/import procedure for the supported JAWS release.
3. The exact URL matching rules, including host, path, query string, and redirect behavior.
4. A test matrix covering the target URL and unrelated URLs.
5. A removal/rollback procedure and a versioned release.

Until those artifacts are added, this repository should be treated as a project description, not as a distributable JAWS customization. Do not follow generic JAWS script installation instructions with files that are not present here.