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

## Parameters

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

## How this relates to automatic deploy detection

Uptriva already detects container deployments on its own by diffing docker and
kubernetes inventories, no pipeline changes needed. That detection sees that an
image changed. This orb adds what inventory cannot know: the commit behind it,
the pipeline URL, who triggered it, and deploys that never reached a container
at all (serverless, host-level rollouts, failed pipelines). Use both; the events
complement each other on the same timeline.

## Without the orb

The orb is a thin wrapper over one endpoint. Any CI system can report
deployments with the same connection token:

```bash
curl -X POST https://api.uptriva.com/api/v1/uptime/ingest/deploy \
  -H "Authorization: Bearer $UPTRIVA_CONNECTION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"environment":"production","sha":"'"$CI_SHA1"'","status":"success"}'
```

## Roadmap

The `verify` command from the integration plan is not in this release. It will
trigger an immediate check run after a rollout and optionally fail the pipeline
when your monitors do not come back healthy. It needs a force-check endpoint in
the Uptriva API first, which is tracked separately.

## License

MIT
