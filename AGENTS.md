# CIVITA instructions for development agents

At session start, read `civita-project-management/AGENT_DEVELOPMENT_POLICY.md` and follow the current CIVITA Agent Development Policy (v1.2, CIVITA-ADR-0009). Resolve it from the CIVITA workspace root, normally `%USERPROFILE%\Documents\CIVITA` on Windows, or from the latest GitHub revision of the project-management repository. If the policy cannot be located, report the missing reference before editing.

- GitHub `main` is the authoritative development baseline. Local checkouts and remote environments are working copies. Before implementation, fetch the latest `main` and preserve any staged, unstaged, untracked, or otherwise unpublished work.
- Read applicable repository instructions.
- Consult the accepted CIVITA scientific decisions for the task. The Geometry Authoring Skill architecture is CIVITA-ADR-INF-0005.
- During pre-release development, work directly from `main` by default. Use a feature branch, pull request, separate worktree, or independent review only when justified by concurrent development, technical complexity, unresolved deficiencies, repository requirements, or substantive scientific risk.
- Implement, test, commit, and push approved, validated changes to `main` promptly, subject to repository protections. Before pushing, integrate the latest `main`; coordinate overlapping work, never overwrite another agent's work, and never force-push. Obtain explicit authorization for protected operations.
- Scientific approval, formal release, confidentiality, and repository-specific workflow requirements remain in force. Publication to `main` is not a formal component release; keep the CIVITA-ADR-0004 pre-release versioning conventions.
- Run the relevant checks and report implementation results, check results, published commits, and unresolved blockers.

## Repository-specific rules

- **Public repository.** Do not copy private project-management records, unpublished research data, or contributor submissions into this repository. Refer to internal governance only by decision identifier where necessary. Obtain permission before using researcher-contributed material in public examples.
- **Scientific authority.** Skills explain how to apply the authoritative specifications in [`civita-schema`](https://github.com/civita-network/civita-schema) and other CIVITA scientific repositories. They must not introduce independent scientific definitions, reproduce entire schemas or standards, or extend scientific schemas. Changes to scientific definitions belong in the authoritative repository and follow its approval process.
- **Skill layout.** Each skill is a directory `skills/<name>/` whose `SKILL.md` front matter conforms to the [Agent Skills specification](https://agentskills.io/specification). `name` must match the directory name. Keep each `SKILL.md` complete within its self-contained distribution ZIP and under 500 lines. Avoid empty directories and duplicated instructions.
- **Versioning.** Version each skill independently with semantic versioning in `metadata.version` of its `SKILL.md`, and update the skill's README and the root skill table to match. Skill versions are independent of the specification versions they reference.
- **Licensing.** Follow [LICENSING.md](LICENSING.md): instructions and documentation are CC BY 4.0, templates and scripts are MIT, and reused CIVITA figures keep their CC0 1.0 terms. Each skill directory carries its own licensing notice so that it can be distributed alone.
- **Checks.** Before publishing a skill change, check the front matter (for example with the Agent Skills `skills-ref validate` tool, when available) and the relative links. Compile changed TikZ templates with `-no-shell-escape` when LaTeX is available. Verify that JSON templates are well-formed. Record checks that could not be run.
- **Deferred infrastructure.** Do not add automated specification retrieval, revision pinning, validation engines, rendering engines, evaluation datasets, or platform-specific integrations without an approved decision.
