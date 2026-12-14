## The autoscaler deploys on BOSH 284

BOSH 284.0.0 renders job templates with version 3.2.0 of Ruby's json gem, and json 3 rejects any generator option it doesn't know. The `golangapiserver` job in app-autoscaler 15.13.1 passed one of those, `indentation`, to `JSON.pretty_generate` in its `info.json` and `catalog.json` templates. Older directors ignored the option, but a BOSH 284 director stops the deploy while rendering templates, with `unknown keyword: indentation`. That happens on every deploy of 15.13.1 to such a director, including a redeploy of a manifest that hasn't changed.

The kit now pins **app-autoscaler 15.13.2**, published from [fivetwenty-io/app-autoscaler-release](https://github.com/fivetwenty-io/app-autoscaler-release/releases/tag/v15.13.2). It drops the option and changes nothing else. The option never had any effect, because two-space indentation is already the default, so the rendered `info.json` and `catalog.json` are byte-identical to what 15.13.1 produced. Every package in 15.13.2 is the same build as in 15.13.1, so the Director has nothing new to compile. The `golangapiserver` job is the only job that changes.

Directors older than 284 deploy 15.13.2 the same way they deployed 15.13.1.

## Upgrading

Bump the kit version and deploy. There are no manual steps, no new parameters, and no certificate or credential changes.
