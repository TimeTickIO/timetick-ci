# TimeTick — CI/CD integrations

Gate your deploys on real OCPP tests. Your pipeline spins up simulators (or uses
your own devices with our CSMS), runs a TimeTick test or test plan, waits for the verdict,
and fails the job if the tests fail.

- **GitHub Actions** — `uses: TimeTickIO/timetick-ci@v1`
- **GitLab CI/CD** — `component: gitlab.com/TimeTickIO/timetick-ci/run-test@1.0.0`
- **Anything else** — one Node file, run it with environment variables

Create the API key in the Timetick portal under **Account (right top corner) → API keys** and store
it as a secret (`TIMETICK_API_TOKEN`).

---

## GitHub Actions

```yaml
jobs:
  ocpp-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: TimeTickIO/timetick-ci@v1
        with:
          api-key: ${{ secrets.TIMETICK_API_TOKEN }}
          test-id: test_id_123
          create-simulators: 2
```

The job turns red when the run fails, and a result table is written to the job
summary.

Run a whole test plan:

```yaml
- uses: TimeTickIO/timetick-ci@v1
  with:
    api-key: ${{ secrets.TIMETICK_API_TOKEN }}
    test-plan-id: plan_id_42
```

Use the existing simulators or hardware instead of creating throwaway ones:

```yaml
- uses: TimeTickIO/timetick-ci@v1
  with:
    api-key: ${{ secrets.TIMETICK_API_TOKEN }}
    test-id: test_123
    simulators: sim_id_1,sim_id_2
    hardware: hw_id_9
```

Use the result in later steps:

```yaml
- uses: TimeTickIO/timetick-ci@v1
  id: timetick
  with:
    api-key: ${{ secrets.TIMETICK_API_TOKEN }}
    test-id: test_id_123
    create-simulators: 2

- if: always()
  run: echo "${{ steps.timetick.outputs.test-run-id }} → ${{ steps.timetick.outputs.status }}"
```

Publish a test report with any JUnit reporter:

```yaml
- uses: dorny/test-reporter@v1
  if: always()
  with:
    name: Timetick tests
    path: timetick-junit.xml
    reporter: java-junit
```

### Outputs

| Output                  | Description                                        |
| ----------------------- | -------------------------------------------------- |
| `test-run-id`           | Id of the test run that was created                |
| `test-plan-id`          | Id of the test plan that was launched              |
| `status`                | Final status (`COMPLETED`, `FAILED`, `SKIPPED`, …) |
| `passed`                | `true` when the run or plan passed                 |
| `app-url`               | Timetick app URL                                   |
| `created-simulator-ids` | Comma separated ids of simulators this job created |

---

## GitLab CI/CD

```yaml
include:
  - component: gitlab.com/TimeTickIO/timetick-ci/run-test@1.0.0
    inputs:
      test-id: test_id_123
      create-simulators: "2"
```

The API key must be a **masked** CI/CD variable named `TIMETICK_API_TOKEN` — it is
read from the environment, not from an input, so it never appears in your
pipeline configuration.

The JUnit report is attached as a report artifact, so results show up in the
merge request **Tests** tab.

The example of run configuration:

```yaml
include:
  - component: gitlab.com/TimeTickIO/timetick-ci/run-test@1.0.0
    inputs:
      test-id: test_123
      simulators: sim_id_1,sim_id_2
      hardware: hw_id_9
```

GitLab-only inputs:

| Input      | Default          | Description                          |
| ---------- | ---------------- | ------------------------------------ |
| `version`  | `1.0.0`          | Which tag of this project to run     |
| `image`    | `node:20-alpine` | Node image the job runs in           |
| `job-name` | `timetick-test`  | Name of the generated job            |
| `stage`    | `test`           | Pipeline stage for the generated job |

---

## Inputs

Shared by both platforms.

| Input               | Default                           | Description                                                        |
| ------------------- | --------------------------------- | ------------------------------------------------------------------ |
| `api-key`           | —                                 | **Required on GitHub.** On GitLab set `TIMETICK_API_TOKEN` instead |
| `test-id`           | —                                 | Test to run (mutually exclusive with `test-plan-id`)               |
| `test-plan-id`      | —                                 | Test plan to launch (mutually exclusive with `test-id`)            |
| `simulators`        | —                                 | Existing simulator ids, comma separated                            |
| `hardware`          | —                                 | Existing hardware device ids, comma separated                      |
| `create-simulators` | —                                 | Create N simulators for this run, delete them afterwards           |
| `model-id`          | first from the project            | Charger model for created simulators                               |
| `endpoint-id`       | first from the project            | Endpoint for created simulators                                    |
| `protocol`          | taken from the charger model      | OCPP protocol for created simulators                               |
| `base-name`         | `ci-run-<timestamp>`              | Name for created simulators, supports name tokens                  |
| `runs`              | as many as the devices fill       | Runs to start, each on its own set of devices                      |
| `sim-world-id`      | first sim world                   | Simulation world to run in                                         |
| `project-id`        | —                                 | Sent as the `x-project-id` header                                  |
| `endpoint`          | `https://app.timetick.io/graphql` | API endpoint                                                       |
| `timeout`           | `30m`                             | Max time to wait for the result                                    |
| `poll-interval`     | `10s`                             | How often to check the status                                      |
| `wait`              | `true`                            | `false` starts the run and returns immediately                     |
| `teardown`          | `true`                            | Delete the simulators this job created                             |
| `junit`             | `timetick-junit.xml`              | JUnit report path                                                  |
| `summary`           | —                                 | Extra markdown results path (the job summary is always written)    |

**`base-name`** accepts the same tokens as the portal — `{NUMBER}`,
`{MODEL_NAME}` and `{PROTOCOL}` — so `pr-{NUMBER}` names the simulators
`pr-1`, `pr-2`, and so on.

**`runs`** decides how many times the test is started. A run uses one device per
requirement, so 20 simulators on a single-device test give 20 runs by default,
each on its own simulator. Set it explicitly to run fewer.

---

## Any other CI

The integration is one Node (20+) file. Inputs are environment variables named
`INPUT_<NAME>`, with dashes replaced by underscores:

```bash
wget -qO timetick.js https://gitlab.com/TimeTickIO/timetick-ci/-/raw/1.0.0/dist/index.js

TIMETICK_API_TOKEN="$TIMETICK_API_TOKEN" \
INPUT_TEST_ID=test_id_123 \
INPUT_CREATE_SIMULATORS=2 \
  node timetick.js
```

## Outcome

| Result                               | Exit code | Pipeline  |
| ------------------------------------ | --------- | --------- |
| Test run or plan `COMPLETED`         | `0`       | continues |
| `FAILED`, `SKIPPED`, or timed out    | `1`       | breaks    |
| Bad configuration, auth or API error | `2`       | breaks    |

On timeout the test run is shut down before the job exits, so nothing keeps
running behind your back.

## Support

support@timetick.io · https://timetick.io
