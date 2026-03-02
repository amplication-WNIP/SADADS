# AGENTS Guide

## 📌 Project Overview
- **Repository Name:** `amplication-WNIP/SADADS`
- **Current Scope:** Single-file documentation project containing only `README.md` with the title `SADADS`.
- **Purpose:** Acts as a placeholder or seed repo. Its main function is to host introductory documentation; no source code, configs, or directories exist yet.
- **Key Implication for Agents:** Every contribution currently revolves around authoring or expanding documentation. Treat `README.md` as the authoritative source for project intent until additional assets are added.

## 🗂 Repository Structure
```
SADADS/
├── README.md
└── AGENTS.md   ← (this guide)
```
- There are **no** subdirectories, build scripts, or configuration files.
- When adding new files, document them immediately in both `README.md` and this guide to keep future agents aligned.

## ⚙️ Development Guidelines
1. **Documentation-first:** Any change should either update `README.md` or add new docs explaining code being introduced.
2. **Adding Code Later:**
   - Create meaningful directories (e.g., `src/`, `docs/`).
   - Update structure diagrams in this file and summarize functionality in `README.md`.
3. **Branching:** Follow the branch specified by automation (`docs/update-agents-md-YYYYMMDD` in scheduled runs) or create topic branches for manual work.
4. **Commit Messages:** Use concise, imperative statements (e.g., “Add initial CLI skeleton”).

## ✅ Quality Standards
- **Accuracy:** Do not reference files, APIs, or behaviors unless they exist.
- **Clarity:** Keep README sections short and comprehensible for new contributors.
- **Consistency:** Maintain consistent markdown styling (H1 for title, H2 for major sections, lists for tasks).
- **Verification:** Since no automated tests exist, manually proofread markdown (use preview if available) and lint spelling when possible.

## 🚨 Critical Rules
- **No assumptions:** Never invent project details, features, or directories.
- **Minimal changes:** If information is lacking, document the limitation explicitly rather than guessing.
- **Traceability:** Cross-reference every new file or instruction inside both README and AGENTS.
- **Coordination:** When scheduled jobs add files (like this one), avoid deleting their outputs unless instructed.

## 🛠 Common Tasks
### Update README.md
1. Open `README.md`.
2. Add or revise sections (e.g., Purpose, Setup, Future Work).
3. Ensure heading levels remain consistent (start with `# SADADS`).
4. Run markdown preview or quick lint check; fix formatting issues.
5. Document summary of change in commit message and AGENTS if it alters repo expectations.

### Add a New File
1. Decide placement (e.g., `docs/guide.md`).
2. Create directory if missing.
3. Update the Repository Structure table above.
4. Mention the new file’s purpose in README (e.g., add a “Documentation” section linking to it).

### Introduce Code & Tests
1. Establish structure (`src/`, `tests/`).
2. Describe runtime requirements in README (language version, dependencies, run commands).
3. Define testing expectations; if adding code without tests, explain rationale and TODOs.

## 📚 Reference Examples
- **Minimal README section template:**
  ```markdown
  # SADADS

  ## Purpose
  Briefly describe why this repo exists.

  ## Usage
  Provide instructions or note that functionality is pending.
  ```
- **Structure snippet for future expansion:**
  ```
  SADADS/
  ├── README.md
  ├── AGENTS.md
  ├── src/
  │   └── index.js
  └── docs/
      └── architecture.md
  ```
  Update this guide when such files are added.

## 🔗 Additional Resources
- No external dependencies or tooling defined yet.
- Recommended tools to use when the project grows:
  - Markdown linting (`markdownlint`, `prettier --parser markdown`).
  - GitHub Issues/Discussions to capture project requirements.
- When actual application code appears, document language/toolchain references here (e.g., Node.js docs, Python packaging guides).
