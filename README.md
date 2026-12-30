# Quartz ports

A port adapts one reviewed release to Quartz. Recipes choose a port by name. The same port can serve multiple recipes. There are no build scripts in a series.

Each project has a directory containing a README, a file named `series`, and numbered UTF-8 Git patches. The first line of series is the SHA-256 digest of the original tar or tar.gz bytes. For Git use the archive digest printed by `proof recipe git`. Each remaining line names a patch to apply in order with one path component stripped. Keep patch names short and end them with .patch.

Document the upstream revision, why each change exists, the test and upstream status. Preserve upstream licensing and attribution. When updating, review the new source, drop upstreamed changes, regenerate patches against a clean tree and review the new lock before publishing.

Use `--ports PATH` to select this checkout during source preparation, locking or building. Rebuilds from an unpacked gem already have a copy of the series. The check in the sibling recipes checkout exercises the full qcat port on both hosts.
