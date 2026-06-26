# Contributing

Welcome to Kubernetes! To learn more about contributing to the [Kubernetes code repo](README.md), check out the [Contributor's Guide](https://git.k8s.io/community/contributors/guide/).

The [Kubernetes community repo](https://github.com/kubernetes/community) contains information about how to get started, how the community organizes, and more.

## Sign the CLA

You must sign the [Contributor License Agreement](https://git.k8s.io/community/contributors/guide/README.md#sign-the-cla) in order to contribute.

## Common defect patterns to avoid

The following guidelines are distilled from recurring issues in recent
`master` merges (controller fixes, validation gaps, test flakes, feature
graduations, and dependency migrations). Treat them as review checklists
in addition to SIG-specific OWNERS expectations.

### 1. Controller and worker lifecycle completeness

Asynchronous controllers and kubelet-style workers must pair **every**
success and failure path with the correct queue or context API.

- On successful reconcile, call `queue.Forget(key)` (or equivalent) unless
  you intentionally `AddAfter` / requeue with a delay. Missing `Forget`
  leaves rate-limiter failure counts stuck and produces mysterious backoff
  growth (see CronJob `processNextWorkItem` class bugs).
- Prefer exhaustive `switch` handling: if you branch on `requeueAfter` vs
  error, include an explicit success/`default` arm that clears backoff.
- Context cancel vs reuse must be intentional. Creating a new
  `context.WithCancel` on every sync can leak or churn; reusing a context
  requires clear rules for when `cancelFn` runs and when a fresh context is
  allocated. Cover pointer stability and post-cancel recreation in unit
  tests.
- Long-lived goroutines (probers, watches) must not assume a per-sync
  context lifetime unless that is documented and tested.

**PR checklist:** trace `processNext*`, `sync*`, and `start*Sync` for every
`return`; confirm each path Forgets, requeues, or cancels appropriately.

### 2. Boundaries, exact matching, and default flips

Many production and test defects are “edge + implicit assumption” bugs.

- **Validate boundaries:** zero, negative, and empty values for quantities,
  steps, durations, and names. If arithmetic or loops consume a `Step`,
  reject `Sign() <= 0` (and similar) in API validation with table tests.
- **Prefer exact matchers in tests and disruption scripts:** broad
  `pgrep etcd` style patterns also match `etcdctl` and race with exiting
  PIDs; prefer exact name matches (for example `pkill -x`) and document
  *why* in a one-line comment so the next editor does not “simplify” it.
- **Feature gate and API default changes:** when a gate graduates to GA or
  defaults flip (for example SELinux mount policy), grep for tests and
  docs that assumed the old default. Explicitly set gates in tests that
  need the previous behavior instead of relying on global defaults.
- Keep field godoc aligned with behavior while a gate remains disable-able;
  put operator-facing caveats in release notes / feature-gate docs when
  field docs are simplified for GA.

**PR checklist:** add at least one zero/negative/empty case for new
numeric or quantity fields; for default changes, list tests updated for
the new default.

### 3. Automation exit codes and dependency / generated-file PRs

CI scripts and large dependency moves fail in predictable ways.

- **Preserve the primary exit status.** If a loop runs module or package
  tests and then post-processes artifacts (JUnit prune, log packing),
  do not let the cleanup step overwrite or mask the test failure code.
  Run reporters only when inputs exist; track `res` from tests and `exit
  "$res"` at the end.
- **Isolate environment pollution** in meta-test scripts (minimum Go
  version, staging module consumers): avoid sourcing full
  `kube::golang::setup_env` into the same shell that must reflect
  consumer defaults; use subshells for tool installs.
- **Dependency and vendor PRs:** review non-vendor, non-generated paths
  first (import restrictions, facade packages, build tags for
  linux/windows/unsupported). Treat `vendor/`, `LICENSES/`, and
  `zz_generated.*` as verify-job territory—run `make update` / pinning
  scripts rather than hand-editing.
- Keep `go.mod`, unwanted-dependency allowlists, and import-restriction
  files consistent in the same commit series.

**PR checklist:** secondary steps cannot change the script’s exit code on
test failure; generated and vendor files are produced by tooling, not
edited by hand in review follow-ups.
