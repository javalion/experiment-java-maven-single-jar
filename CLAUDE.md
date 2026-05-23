# CLAUDE.md

## Decision Log

After applying any changes to this project, create or update `decision.log` in the project root with an entry for each change made.

### Entry format

```
[GMT Timestamp] Summary Sentence. Reason Sentence.
```

### Example

```
[2026-05-23T14:32:00Z] Added null check to UserService.getById(). Prevented NullPointerException when the database returns no result for an unknown user ID.
```

### Rules

- One entry per logical change or group of closely related changes.
- Timestamp must be in ISO 8601 UTC format: `YYYY-MM-DDTHH:MM:SSZ`.
- Summary sentence: what was changed (file, method, configuration, etc.).
- Reason sentence: why the change was made (bug fix, requirement, improvement, etc.).
- Append new entries at the bottom of the file; never overwrite existing entries.
