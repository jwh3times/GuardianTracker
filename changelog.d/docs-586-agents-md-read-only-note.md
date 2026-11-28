### Fixed

- `AGENTS.md` no longer says a read-only agent's generated Codex file gets
  `sandbox_mode = "read-only"`. It says the read-only fact survives only as a
  line opening the agent's `developer_instructions`, which nothing enforces,
  since Codex ignores `sandbox_mode` in a custom agent file.
