# Changelog

All notable changes to the WarEra Wiki repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.1.0 - 2026-08-17

### Added
- Standardized Open Knowledge Format (OKF v0.2) YAML frontmatter across all 235 wiki documents (`okf_version`, `type`, `tags`, `generated`, `sources`, `status`, `stale_after`).
- Dedicated progressive disclosure catalog indices: [`index.md`](./index.md), [`country/index.md`](./country/index.md), [`equipment/index.md`](./equipment/index.md), and [`items/index.md`](./items/index.md).
- Automated Cheerio table sanitization converting upstream HTML summary tables in country dossiers into clean GitHub Flavored Markdown pipe tables.

### Changed
- Standardized internal links to relative Markdown targets for offline and hybrid search consumption.

## 1.0.0 - 2026-08-17

### Added
- Complete WarEra game encyclopedia with 33 core topic guides
- National economic models, market mechanics, and commodity exchange guides
- Military ranking system, combat mechanics, and damage calculation formulas
- Political hierarchy, lawmaking process, congress, and elections documentation
- Full catalog for raw materials, processed items, and equipment tiers
- Global country dossiers across all continents and territories
