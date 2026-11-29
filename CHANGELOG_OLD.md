# Older changes
<!--
	Placeholder for next versions:
	### __WORK IN PROGRESS__
-->
## 0.3.0 (2026-11-20)
* (SpongeTroN86) feat: add expert mode option (`expertMode`) to toggle creation of raw `Parameter.*` states
* (SpongeTroN86) feat: automatically filter and clean up `Control.*` and `Parameter.*` states based on user permissions (User vs. Installer)


## 0.2.0 (2026-11-20)

* (SpongeTroN86) **BREAKING CHANGE:** Standardized all `Live.*` and `Control.*` state IDs to English naming conventions (existing scripts and visualizations must be updated)
* (SpongeTroN86) feat: add control states for charging current limit (`AcALim`), charging lock (`ChrgLok`), and target charging plan (`Plan.En`, `Plan.DurTmm`, `Plan.StopTm`)
* (SpongeTroN86) feat: add date-to-epoch helper state (`Control.planTargetTimeInput`)
* (SpongeTroN86) feat: add 5-second rate limit, duplicate filtering, session energy validation, and automatic state reset on blocked commands

## 0.1.12 (2026-11-20)

* (SpongeTroN86) fix: remove specific schedule time from dependabot configuration
  feat: add placeholder for future changes in CHANGELOG_OLD.md

## 0.1.11 (2026-11-19)

* (SpongeTroN86) feat: update README files for improved documentation and add German translation

## 0.1.10 (2026-11-19)

* (SpongeTroN86) Added multi-language support (`de`, `en`, `es`, `fr`, `it`, `nl`, `pl`, `pt`, `ru`, `uk`, `zh-cn`) for states, logs, and configuration.

## 0.1.9 (2026-11-18)

* (SpongeTroN86) Updated README documentation and fixed repository metadata in io-package.json

## 0.1.1 (2026-11-18)

* (SpongeTroN) initial release
