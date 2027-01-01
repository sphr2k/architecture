# Loading the agent guides

The source repositories contain small, stable entry points. Their only job is to select a guide and explain how to load it. Edit the rules here once. A change on main takes effect on the next assignment.

1. Resolve the upstream main commit at the beginning of each assignment. Keep that SHA for all reads in the assignment, including delegated work.
2. Read the relevant [homelab](repos/homelab.md), [platform](repos/platform.md), [cloud](repos/cloud.md), [t3os-remix](repos/t3os-remix.md), [hyper](repos/hyper.md) or [CI](repos/ci.md) guide. For products adopting either Worker application profile, read the [Worker application guide](shared/worker-applications.md). Follow task-specific links relative to the file containing the link. Repository commands run in the source checkout unless specified otherwise.
3. For an available local object use `git -C "$ARCHITECTURE_DIR" show "${REV}:$path"`. Otherwise retrieve the same file at the pinned SHA from GitHub. Avoid switching the operator's branches or executing downloaded scripts.
4. Offline, use the last fetched `origin/main` in a trusted architecture clone. Disclose the cached revision. If no guide can be read, report the missing guide before changing state.

For a new repository, add its guide first and verify the published route before installing the pointer. To move a path, preserve the old entry point until all consumers have switched. Check every linked document from a clean checkout. Test a pinned read outside the normal workspace layout. A release or deployment still follows its own authorization rules.
