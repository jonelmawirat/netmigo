# NetMigo development process

Use the [project context](PROJECT_CONTEXT.md) for the repository and governing tracker. NetMigo's shared Synapse project holds the versioned flows, data lineage and scenarios. Use the application code and tests as evidence of current behavior. Keep existing documentation through review of its replacement.

## Set up Synapse on your machine

Every developer completes the local CLI setup. Ask the maintainer for the private team onboarding handoff, which identifies the shared Workbench project, approved client release and a known run. Authors use Modify access. Reviewers can use View. Keep the project binding and evidence from the private workspace in the team's private records. Use the issue number in public PRs.

Use this prompt in Codex from the checkout.

> Set up Synapse for this checkout using [private team onboarding handoff]. Follow AGENTS.md. Check the approved release against the installed tools, reuse saved access, and install or update the verified user-scoped tools if needed. Read the intended project head and reopen the setup run. If the project is empty, confirm the empty head and prepare the first flow on a review branch. Ask me for any project access or passkey approval you need.

1. Look for `synapse` and `flow` on PATH and in `~/.synapse/bin` on Mac. On the signed Mac pilot read the installed version and source from `~/.synapse/install.json` and compare them with the operator's current approved release for the workspace. Reuse the compatible pair. If an approved update is needed, verify the package, platform and signer and use the operator's installer to update the CLI and helper together in user scope. Verify the installed release afterward. A failed verification preserves the working pair and is recorded as a setup blocker if the current tools cannot be used.
2. Use the Workbench link from the handoff to identify the origin and project. Reuse the developer's saved connection on this Mac. For first access, open **My assistant access → Connect a Mac**, choose the project scope and approve once with the developer's passkey. Use the resulting project connection in subsequent chats and worktrees. Keep the app's shared project binding in private local setup and scope any rehearsal binding to that rehearsal.
3. Run `synapse --help` and read Project Head with the installed client. Reopen the known run at its pinned revision. An authenticated empty head is valid on a fresh project. Report the checked release, project, access and run or confirmed empty state. This is the local setup check for each developer.

## Identify the governing flow

1. Read the governing issue, source, tests and existing documentation. Record the consuming Git commit.
2. Search Synapse at the intended project and revision using the trigger, handler and stable IDs. Follow continuation pages. If coverage is missing, record the search and start with the smallest useful flow.
3. Use the app issue number to pair the code branch with the Synapse review branch. The assigned developer owns the update and verification for that issue. The maintainer coordinates overlapping changes and integration.

At intake and when scope changes, ask and answer these questions in chat with evidence.

- Which project, flow and revision govern this task?
- What behavior and data are affected, and what is still unknown?
- Which scenario will prove the expected behavior or failure?

## Model, validate, and review

1. Trace the actual trigger, handlers, decisions, data reads and writes, response and applicable background work. Reference the consuming commit, source paths and stable flow, step and field IDs. Record the expected behavior, proposed changes and any unverified external boundary.
2. Cover representative normal and relevant error, timeout, retry or delayed effects with sanitized fixtures. Use local `flow validate` and `flow simulate` when the compatible local validator is available. Otherwise use the [hosted authoring and simulation guide](https://synapse.arkline.ph/v1/guide). Run source-backed app tests where possible and capture the supported behavior separately from modeled outcomes.
3. Publish to `review/PROJECT/TOPIC` with the expected tip. Reopen the exact accepted revision, simulate it, and check the saved attempts and an important write or source. If the branch moved, reconcile the changes and rerun the affected cases before relying on the new evidence. Revert a change with a new revision and rerun the original cases.
4. Include **Synapse impact** in the app PR. Use **Verified** with an evidence reference or **No impact** with a short reason. Review the tested code commit and model revision together. If evidence is blocked, keep the behavior review pending and record the reason. Track the matching integrated app version and promote the reviewed flow through the project's qualified merge path. Use private channels or the private Synapse review for detailed links, runs, and source evidence.

At review, ask and answer in chat with evidence.

- Which published revision, run and attempt did you reopen and verify, and what was observed in the real app versus simulated?
