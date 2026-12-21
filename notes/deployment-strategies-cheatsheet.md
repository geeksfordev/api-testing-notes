# Deployment strategies cheat sheet: recreate, rolling, blue-green, canary and shadow

Notes I keep for picking a release approach. Short on theory, heavy on "when does this go wrong." For a longer write-up with Kubernetes examples, this guide on [deployment strategies](https://keploy.io/blog/community/deployment-strategies) covers each one in more depth.

## Recreate

Stop all old instances, start all new ones.

- **Good for:** internal tools, batch jobs, dev environments, anything where a minute of downtime is fine.
- **Goes wrong when:** the new version doesn't start. You now have zero instances running.
- **Rollback:** redeploy the old version. Same downtime again.

## Rolling

Replace instances a few at a time. The Kubernetes default.

- **Good for:** most stateless services with good health checks.
- **Goes wrong when:** readiness probes lie. Pods marked ready before they can serve traffic cause errors mid-rollout.
- **Setting I always use:** `maxUnavailable: 0` with a real readiness probe, so capacity never drops.
- **Rollback:** `kubectl rollout undo`, which is another rolling update in reverse. Not instant.

## Blue-green

Two full environments. Deploy to the idle one, test it, switch the router.

- **Good for:** releases where you need instant rollback and can afford double infrastructure for a while.
- **Goes wrong when:** the database schema isn't compatible with both versions. Both environments share data.
- **Switch at:** load balancer, Kubernetes Service selector or mesh. Avoid DNS switching, clients cache records.
- **Rollback:** point the router back. Seconds.

## Canary

Send a small share of real traffic to the new version, widen in steps.

- **Good for:** high-traffic services where you want real-user signal with limited blast radius.
- **Goes wrong when:** traffic is too low for the metrics to mean anything, or nobody defined what "bad" looks like before starting.
- **Needs:** weighted routing (mesh, Ingress controller, Argo Rollouts, Flagger) and metrics you can compare between versions.
- **Rollback:** set the canary weight to 0.

## Shadow

Copy live requests to the new version, discard its responses.

- **Good for:** rewrites and migrations where correctness matters and you want zero user exposure.
- **Goes wrong when:** mirrored writes hit real databases, email or payments. Isolate or stub side effects.
- **Costs:** a second copy of the service and its dependencies while it runs.
- **Rollback:** nothing to roll back. Users never touched it.

## Feature flags

Not a deployment strategy exactly, but it changes the decision. Code ships to everyone, a runtime switch decides who sees it.

- **Good for:** separating deploy from release, gradual exposure, killing a feature without redeploying.
- **Goes wrong when:** old flags pile up and nobody remembers what they do. Good [feature flag management](https://keploy.io/blog/community/feature-flags) means an owner and an expiry date for each flag.
- **Test:** both states. Flag on and flag off are two different programs.

## How I choose

1. Can I take downtime? Recreate.
2. Stateless with good probes and normal risk? Rolling.
3. Need instant rollback? Blue-green.
4. Want real-user signal on a big change? Canary.
5. Replacing something nobody fully understands? Shadow first, then blue-green or canary.

## Things that apply to all of them

- None of these stop a bad release. They limit how many people see it. Test before deploying.
- Database changes need expand and contract: add new columns first, migrate, remove old ones in a later release.
- Practice rollback before you need it.
