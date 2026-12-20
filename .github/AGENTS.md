# .github/ Agent Context

## Pull request flow

- Required checks on `main`: `CI` (`ci.yml`: pre-commit and the script tests), `jira-reference` (`jira-reference.yml`) and `E2E` (written by the OSAC CI app). One approval is needed; a push dismisses it.
- `e2e-pr.yml` decides, from the live state of the pull request, whether the full-install suites start: a person with write access approved the head commit (or CodeRabbit, for a branch of this repository, never for a fork) and no other required check failed. The decision, the `E2E` check, its suite lines and the housekeeping are the shared workflows of osac-ci (`osac-project/osac-ci`, pinned by commit with the release tag in a comment). The rules are in osac-ci `policy/flow.yml`; this repository cannot change them.
- `.github/e2e-policy.yml` and `.github/filters/ci-filters.yml` say which suites a change needs; they are read from the default branch, never from the pull request. A `manual_only` suite appears in the pull-request checkbox comment but does not run automatically or join the required `E2E` total.
- The decision in `e2e-pr.yml` starts each suite as a separate workflow run, as mapped in `.github/e2e-policy.yml`. The `bmaas-netris` and `vmaas-netris` suites run for a change under `infra/netris/` (the `netris-infra` filter) and, like the other automatic suites, count in the required `E2E` check and run in the merge queue (`e2e-queue.yml`). Each has a separate Netris PR workflow, and a matching label trigger that runs its workflow against the pull request's test-infra commit. The `caas-netris` suite is `manual_only`: it has its own PR workflow but no merge-queue job and does not join the required `E2E` total. There is no stretched Netris workflow: the stretched networking suite runs only by hand with `make e2e INFRA=netris DEPLOY_SUITE=full TEST_SUITE=stretched`. The caller and reusable workflow come from the default branch, so these runs do not exercise workflow-definition edits in the pull request. CODEOWNERS requires wg-infra for those workflow files. AI diagnosis and anything that uses OIDC stay off for pull request runs (`enable-ai-diagnostic: false`). A suite run again with GitHub's button sends `workflow_run` `in_progress` and no `requested`, so `e2e-pr-rerun.yml` (a workflow of its own, listing the `E2E <Suite> PR suite` workflows) shows the new attempt on the suite's line and on the `E2E` check; keep its list in step with `e2e-pr.yml`.
- `e2e-queue.yml` runs the suites for a merge queue entry and writes `E2E` for it. `bot-approve.yml` lets the OSAC CI app approve Dependabot dependency updates that need no person (a workflow change is never approved without a person).
- The `e2e-*-full-install-caller.yml` workflows keep only their `schedule` and `workflow_dispatch` triggers, except the BMaaS and VMaaS Netris callers, which also have the `pull_request_target` label triggers.
- Pins of osac-ci move by the Dependabot group `osac-ci`.

## Testing

| Area | Required coverage | Command | Boundary |
|---|---|---|---|
| CaaS caller and reusable selection | [DEV] Unit/Contract checks in osac | From the osac checkout: `OSAC_TEST_INFRA_DIR=/path/to/osac-test-infra uv run pytest -n 0 tests/unit/test_caas_ci_suite_policy.py` | Real caller YAML and path-selection Bash, temporary test directories; no deployed services or E2E execution. Tests remain in osac, not this repository. |

Run the script tests (CI runs the same commands as the `script-tests` job of `ci.yml`):

```bash
python3 -I .github/scripts/redact_test.py
python3 -I .github/scripts/test_activate_ironic.py
python3 -I .github/scripts/test_ai_diagnose_failure.py
python3 -I .github/scripts/test_manage_virtual_bmh_vms.py
python3 -I .github/scripts/test_raw_inventory.py
python3 -I .github/scripts/test_setup_virtual_bmh.py
python3 -I .github/scripts/test_reconcile_bmhs.py
python3 -I .github/scripts/test_upsert_pr_comment.py
bash .github/scripts/discover-audit-runs-test.sh
```
