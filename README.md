# FlClash batch-check build

Builds a FlClash Android arm64 APK with a batch node check page
(exit IP / IP purity score / delay / download speed per node, without
switching the current connection).

The workflow clones FlClash at a pinned commit, applies
`patches/flclash.patch` and `patches/concord.patch`, then packages the APK
with the upstream `tool/package.dart`. The APK is debug-signed with the
`.dev` application id suffix, so it installs alongside the official app.
