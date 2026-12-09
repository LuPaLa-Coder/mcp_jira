# 📝 Hermes Agent - Changelog

**Author**: Paolino Salamone  
**Project**: Hermes Agent • Documentation Suite

All notable changes to the documentation suite are recorded here.

---

## [1.4.0] - 2026-12-09

Corresponds to the NuGet package `JiraCli-Mcp` 1.0.9.

### Added
- `search --limit N`: stop after N issues in total, across pages (one JSON object per line). `--max-results` stays the page size.
- `issue comment-update KEY COMMENT_ID --body "..."` / MCP tool `update_comment`: edit an existing comment (Cloud and Server/DC).
- MCP read-only mode: `mcp serve --read-only` (41 read tools) and `--tools a,b`, also via `JIRA_MCP_READ_ONLY` and `JIRA_MCP_TOOLS`. Unknown names, unknown options and typos stop the server with exit code 1.

### Fixed
- `search --fetch-all` returned only the first page on Jira Cloud; it now follows every page on Cloud and on Server/Data Center, and stops with an error if Jira repeats a pagination cursor.
- `project list` / `get_all_projects` on Jira Cloud returned only the first page of projects; it now returns all of them.
- Commands exit with code 130 when cancelled, and `search --max-results` rejects non-positive values.

### Changed
- 70 MCP tools in total.

## [1.3.1] - 2026-11-14

### Changed
- Documentation aligned with the NuGet package `JiraCli-Mcp` 1.0.8: new README, `COMMANDS.md` added, tool count corrected to 69, command-name note in `MCP-SETUP.md`.
- Binaries rebuilt and published as release v1.3.1.

## [1.3.0] - 2026-10-26

### Added
- `issue changelog` / MCP tool `get_issue_changelog`: change history of an issue (Cloud and Server/DC).
- `--fields` on `search` (MCP: `fields` on `search_issues_jql` and `search_issues_jql_post`), e.g. to include attachments and comments.
- `issue update --assignee` / `--assignee-name` and `issue assign --name`.

### Fixed
- Assigning issues on Jira Server/Data Center: the username is now sent as `name` instead of `accountId`.
- `search_issues_jql_post` accepts `startAt`, so Server/DC can be paged (no `nextPageToken` there).
- `download_attachment` now tells "not authenticated" (401, with session/MFA status) apart from "attachment not found" (404).

---

## [1.1.0] - 2025-01-15

### Added
- ✨ **Author Attribution**: Added "Paolino Salamone" as official author across all documentation files
- ✨ **Author & Credits Section**: New section in public README.md with author information and documentation policy
- ✨ **Author Retention Rule**: Updated HermesAgent.md sanitization rules to preserve author attribution during publishing workflow
- ✨ **MANIFEST.md Author Policy**: Documented author attribution policy and signature requirements
- ✨ **CHANGELOG.md**: Version tracking for documentation suite

### Updated
- 📝 **HermesAgent.md**: Enhanced with author attribution signature in header, sanitization rules, validation check, workflow diagram, and footer
- 📝 **MANIFEST.md**: Added author signature and updated tagging section to include author retention policy
- 📝 **README.md (Public)**: Added Author & Credits section, cleaned up duplicate sections
- 📝 **All .md files**: Added `**Author**: Paolino Salamone` to headers (all files)

### Policy Changes
- **Author Attribution**: All generated documentation now carries author signature: `**Author**: Paolino Salamone`
- **Sanitization Rule Update**: HermesAgent.md now preserves author name during publishing transformation
- **Signature Verification**: Phase 6 validation now checks for author attribution in all files

### Validation
- ✅ Documentation suite: author attribution present across source files
- ✅ Published docs: author attribution present across public files  
- ✅ Zero internal references in public docs (maintained)
- ✅ Hermes Agent branding: Maintained across all files
- ✅ Binary integrity: Preserved (70 MB)

---

## [1.0.0] - 2025-01-10

### Initial Release
- 🎯 **HermesAgent.md**: 7-phase orchestration prompt for automated publishing workflow
- 📦 **MANIFEST.md**: Internal documentation structure and publishing workflow reference
- 📚 **SERVICES.md**: Complete reference of 17 MCP tools (issue, attachment, project, field operations)
- 📖 **INSTALLATION.md**: Binary installation guide (source and public versions)
- 🔧 **CONFIGURATION.md**: Jira Cloud/Server authentication setup (source and public versions)
- 🔌 **MCP-SETUP.md**: Claude Desktop & GitHub Copilot CLI integration (source and public versions)
- 🆘 **TROUBLESHOOTING.md**: 50+ issue resolution scenarios (source and public versions)
- 🏗️ **Dual-doc model**: Source (development) + Public (distribution) with automated sanitization

### Features
- Automated sanitization workflow (7 phases)
- Internal reference removal (paths, internal mentions)
- Brand preservation (Hermes Agent tag)
- Binary immutability (70 MB executable preserved)
- Publication verification and reporting

---

## 📌 Documentation Signature

All changes in this changelog are attributed to:

**Hermes Agent** • MIT License  
**Author**: Paolino Salamone  
**Version**: 1.4.0  
**Last Updated**: 2026-12-09

---

## 🔄 Publishing Workflow

Every change follows the HermesAgent orchestration:

```
Source Doc Edit
    ↓
esegui HermesAgent.md (7-phase automation)
    ↓
Public Repo Update (sanitized + authored)
    ↓
Manual git commit/push
```

For details, see [HermesAgent.md](HermesAgent.md)
