# Uptriva CircleCI orb

Report deployments from your CircleCI pipelines to Uptriva. Each deploy becomes
an event on your status page timeline, can fire event rules (incidents, alerts,
webhooks) and feeds the deploy correlation in AI incident analysis: when a
monitor starts failing minutes after a rollout, the analysis already knows.

```yaml
version: 2.1

orbs:
  uptriva: uptriva/monitoring@1.0.0

workflows:
  ship:
    jobs:
      - deploy-production
      - uptriva/notify-deployment:
          environment: production
          requires:
            - deploy-production
```

> The orb is not yet published to the CircleCI registry; namespace
> registration is pending. This repository is exactly what will be published.
> Until the registry listing lands, the curl endpoint documented below reports
> deploys from any CI system with the same connection token.

## Setup

1. In the Uptriva Connection Hub, add a CI/CD pipeline connection. Uptriva
   issues a scoped token that starts with `conn_` and can do exactly one thing:
   report deployments. No account access, no read permissions, revocable per
   connection.
2. Add it to CircleCI as the `UPTRIVA_CONNECTION_TOKEN` environment variable,
   ideally in a context so every project can share it.

That is all. The first deploy after that shows up in your event log.

## What gets reported

The orb collects the pipeline context CircleCI already knows and sends it along
with the deploy: commit sha, branch, repository, build URL, workflow id, job,
build number and the actor who triggered it. No manual bookkeeping, no extra
metadata files in your repo.

```json
{
  "provider": "circleci",
  "environment": "production",
  "version": "1f2a3b4...",
  "pipeline_url": "https://circleci.com/...",
  "branch": "main",
  "actor": "dodoairliness"
}
```

## Reporting failed deploys

A deploy that never rolled out is invisible to infrastructure monitoring, yet
it matters for your timeline. Report it from the deploy job itself:

```yaml
jobs:
  deploy-production:
    docker:
      - image: cimg/base:current
    steps:
      - checkout
      - run: ./deploy.sh
      - uptriva/notify-deployment:
          when: on_fail
          status: failed
          environment: production
```

## Gating the pipeline on post-deploy checks

`uptriva/verify` forces an immediate check run on your monitors right after a
rollout and waits for the results, instead of letting the next scheduled
interval decide minutes later whether the deploy broke anything.

```yaml
workflows:
  ship:
    jobs:
      - deploy-production
      - uptriva/verify:
          monitor-ids: "8b1d2f9a-1111-4a2b-9c3d-4e5f6a7b8c9d"
          requires:
            - deploy-production
```

When every monitor reports `up`, the step passes and the workflow continues.
Any `down` or `degraded` result fails the job by default — canary-style
gating, so a broken rollout stops the pipeline instead of your users finding
it first. Set `fail-on-unhealthy: false` to only report the outcome.

`monitor-ids` takes a comma-separated list; you find a monitor's ID in its URL
in the dashboard or via the CLI. Agent- and connection-bound monitors are
skipped server-side with a reason, since their checks are not queue-driven.
The same `conn_` token as `notify-deployment` authenticates the request — it
also only works against monitors on the connection's own status page.

## Parameters

`uptriva/notify-deployment`:

| Parameter | Default | Purpose |
|---|---|---|
| `connection-token` | `UPTRIVA_CONNECTION_TOKEN` | env var name holding the connection token |
| `environment` | `production` | deploy environment name |
| `version` | `$CIRCLE_SHA1` | version or commit |
| `status` | `success` | `started`, `success` or `failed` |
| `event-name` | `deploy` | the name event rules match on |
| `title` | generated | event title |
| `url` | empty | URL of the deployed service |
| `monitor-id` | empty | attach the event to a monitor |
| `api-url` | `https://api.uptriva.com` | API base URL |
| `fail-on-error` | `false` | fail the job when delivery fails |

`uptriva/verify`:

| Parameter | Default | Purpose |
|---|---|---|
| `connection-token` | `UPTRIVA_CONNECTION_TOKEN` | env var name holding the connection token |
| `monitor-ids` | required | comma-separated monitor IDs to check |
| `timeout` | `180` | max seconds to wait for all results |
| `poll-interval` | `5` | seconds between status polls |
| `api-url` | `https://api.uptriva.com` | API base URL |
| `fail-on-unhealthy` | `true` | fail the job when a monitor is not up |
| `fail-on-error` | `false` | fail on transport errors or timeout |

## How this relates to automatic deploy detection

Uptriva already detects container deployments on its own by diffing docker and
kubernetes inventories, no pipeline changes needed. That detection sees that an
image changed. This orb adds what inventory cannot know: the commit behind it,
the pipeline URL, who triggered it, and deploys that never reached a container
at all (serverless, host-level rollouts, failed pipelines). Use both; the events
complement each other on the same timeline.

## Without the orb

The orb is a thin wrapper over two endpoints. Any CI system can report
deployments and gate on post-deploy checks with the same connection token:

```bash
curl -X POST https://api.uptriva.com/api/v1/uptime/ingest/deploy \
  -H "Authorization: Bearer $UPTRIVA_CONNECTION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"environment":"production","sha":"'"$CI_SHA1"'","status":"success"}'

curl -X POST https://api.uptriva.com/api/v1/uptime/ingest/verify \
  -H "Authorization: Bearer $UPTRIVA_CONNECTION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"monitor_ids":["8b1d2f9a-1111-4a2b-9c3d-4e5f6a7b8c9d"]}'

curl https://api.uptriva.com/api/v1/uptime/ingest/verify/<run_id> \
  -H "Authorization: Bearer $UPTRIVA_CONNECTION_TOKEN"
```

The verify POST returns a `run_id`; poll the GET until `complete` is true,
then `passed` carries the verdict. Runs expire after one hour.

## License

MIT
