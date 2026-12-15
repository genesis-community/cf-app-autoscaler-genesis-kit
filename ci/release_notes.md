<!--- Release Notes for v6.0.0 -- Do not move --->
## App Autoscaler kit 6.0.0

This release makes the kit deploy on BOSH 284, applies the CF compatibility overlays for the first time, and adds an opt-in resolute feature, a `pve_az` parameter, and PVE network and storage lookup from the OCFP vault config. The kit's name stays `cf-app-autoscaler`.

### Breaking changes

You need to redeploy the autoscaler environment after you upgrade. In earlier releases a bug kept the log-cache and instance-identity overlays from ever being added to any environment, because the blueprint read the CF kit version from a key that nothing set and always fell back to 0.0.0. The blueprint now reads the right key, so those overlays now apply, but only when the CF kit is version 2.3.0 or later. Environments on an older CF kit see no change. After the redeploy, metrics collection moves to log-cache, and the metrics forwarder's mTLS endpoint trusts the CF instance-identity CA. No other kit needs a redeploy.

On PVE, the cloud config used to fall back to the bridge `lvnet001` and the storage `zfs-1` when the environment file didn't set them. The kit now resolves each setting from `bosh-configs.cpi.pve_network_bridge` and `bosh-configs.cpi.pve_disk_storage` in the environment file first, then from the OCFP vault config under `cpi/pve`, and only then from the defaults `vmbr0` and `local-lvm`. If your environment relied on the old defaults, set both values in the environment file before you redeploy.

### Genesis minimum

This kit needs Genesis 3.1.0 or later, the same as 5.1.1.

### BOSH releases the kit pins

By default the kit pins these releases.

- app-autoscaler 15.13.2
- postgres 48
- bosh-dns-aliases 0.0.4
- routing 0.343.0
- loggregator-agent 7.7.3
- bpm 1.4.26
- os-conf 23.0.0, only with the ocfp trusted certificates

The `resolute` feature pins bpm 1.4.41 and postgres 57.0.0 in place of the defaults, because bpm releases before 1.4.41 bundle a tini that fails to compile on resolute, and postgres 54.0.0 builds on resolute without producing a `bin/` directory, so postgres never starts. The feature also keeps PostgreSQL at version 15, so the data directory stays where it is and no `pg_upgrade` runs during the stemcell change.

### The autoscaler deploys on BOSH 284

BOSH 284.0.0 renders job templates with version 3.2.0 of Ruby's json gem, and json 3 rejects any generator option it doesn't know. The `golangapiserver` job in app-autoscaler 15.13.1 passed one of those, `indentation`, to `JSON.pretty_generate` in its `info.json` and `catalog.json` templates. Older directors ignored the option, but a BOSH 284 director stops the deploy while rendering templates, with `unknown keyword: indentation`. That happens on every deploy of 15.13.1 to such a director, including a redeploy of a manifest that hasn't changed.

The kit now pins **app-autoscaler 15.13.2**, published from [fivetwenty-io/app-autoscaler-release](https://github.com/fivetwenty-io/app-autoscaler-release/releases/tag/v15.13.2). It drops the option and changes nothing else. The option never had any effect, because two-space indentation is already the default, so the rendered `info.json` and `catalog.json` are byte-identical to what 15.13.1 produced. Every package in 15.13.2 is the same build as in 15.13.1, so the Director has nothing new to compile. The `golangapiserver` job is the only job that changes.

Directors older than 284 deploy 15.13.2 the same way they deployed 15.13.1.

### Features

The opt-in `resolute` feature sets the stemcell OS to ubuntu-resolute. It refuses an environment that sets a different `params.stemcell_os`, and it refuses ubuntu-resolute without the feature. The default stays ubuntu-noble. If you move an existing deployment from noble to resolute with its data kept, MANUAL.md describes the one-time postgres collation refresh.

The new `pve_az` parameter picks the availability zone that every instance group uses on PVE. It defaults to `z2`, which is what the kit used before, so existing environments don't change.

The kit also reports the pinned app-autoscaler version correctly in its exodus data.

### Fixes

The event generator now dials log-cache by its full name, `log-cache.service.cf.internal`, and verifies the name `log_cache`, which the certificate already carries. Single-label names stopped resolving on noble, so before this fix the event generator couldn't reach log-cache and no app ever scaled. Nothing needs re-issuing.

The `bind-autoscaler` addon no longer prints the service broker password in its progress output, a stray exodus call that warned about an undefined key is gone, the spec fixtures now give `genesis check` a valid BOSH CA, and the kit no longer deletes the postgres variables twice.
