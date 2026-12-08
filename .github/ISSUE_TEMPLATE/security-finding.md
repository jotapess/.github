---
name: Security finding
about: One vulnerability, outdated dependency, or code scanning finding in one repo
title: "[Severity] <package or finding> in <repo>"
labels: security
assignees: ''
---

**Repo:**
**Scope:** org | personal
**Source:** Dependabot | CodeQL | OSV | CISA KEV | vendor | Socket | manual (link)
**Severity:** Critical | High | Medium | Low
**Affected:** package, version range, file paths
**Known exploited:** yes | no (CISA KEV)
**Proposed fix:** target version or code change

### Acceptance criteria
- [ ] Vulnerable version or finding no longer reported by the source
- [ ] Build and tests pass in CI
- [ ] PR linked to this issue and approved by a human

**Assigned to:** Claude
