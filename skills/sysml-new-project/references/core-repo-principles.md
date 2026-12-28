# SysMLEdge project repo open-gate principles

## Classify

- The subject is the git repo root. It qualifies when its README declares SysMLEdge-based SSOT or `project.toml` carries the desk identity.
- A similarly named parent folder is not a second repo. Use the root that contains `project.toml`.
- `project.toml` key `repo` must equal that directory name. If it differs, report the mismatch and do not rename anything.
- Other model-based project repos (not SysMLEdge-based) are out of scope. Stop and follow `system-nesting` (Model-based repositories section) and that repo's `AGENTS.md`.

## Submodules

- Run `git submodule update --init --recursive` only when `.gitmodules` exists at the repo root.
- Read `.gitmodules` for paths and URLs. Do not assume every tree pins `sysml-models/libs`.
- A non-zero exit code is a gap in the open report. Do not delete or re-point a submodule to force success.

## Identity

- `projectId` is `[project].name` in `project.toml`. If the optional `[project].desk_id` is set, it names the SysMLEdge desk; otherwise use `name`. Copy that string into `rev_status`. Do not invent or reuse another tree's id.
- Operator `README.md` must state the SSOT kind: **repo-based** or **SysMLEdge-based**. If the line is missing, record the gap. Do not guess the kind from the folder prefix alone.
- `AGENT-CONTEXT.md`, when present, holds the optional working-memory pointer and the current task cue. Working memory is not the SysMLEdge MCP and not the model SSOT.

## Face

- Product MCP is `sysmledge` / `user-sysmledge`.
- `rev_status` is allowed without a human gate. `openProject` and `closeProject` stay human-gated. This skill does not call them.
- When `rev_status` shows `working_ssot=graph` for this `projectId`, the desk is the working model. `sysml-models/` is the backup after a human Save.
- When the face is unbound, or `rev_status` errors, files under `sysml-models/` are the only editable model until a human `openProject` sticks. Do not pretend graph reads succeeded.

## Hand-off

- After the open report, modelling changes follow `sysml-modeling-workflow`.
- On a bound desk, changes are staged on the desk (`stageEdit` / `stageDelta`). A staged proposal is not the SSOT until a human-approved Save.
- Part folders and allocate rules stay in the open repo's `AGENTS.md` and repo rules folder. `deploy.sysml` wins over `[parts].roots` in `project.toml`.

## Retrieval seeds

SysMLEdge project repo, open repo, submodule, project.toml, projectId, README SSOT, rev_status, SysMLEdge face, model-based repo stop
