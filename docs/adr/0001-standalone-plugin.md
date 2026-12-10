# Ship one standalone plugin directory

Retrospectively recorded from existing implementation and historical design.

Ship only `plugin/`, with its manifest and package entry point, as a standalone
Hermes directory plugin. Use synchronous host hooks and the normal reply channel
instead of a separate notification service, platform-specific bots, or a PyPI
runtime package. This keeps provider code and shared modules in one installable
location; a dedicated directory is safer than maintaining an exclusion list for
the entire repository.

The former loose-file plus external-library split did not match Hermes discovery.
The trade-off is dependence on host enablement and lifecycle: users must enable
the plugin, and streaming may deliver a reply before a footer rewrite. The second
preflight hook shares the same installation, not a second deployment mechanism.

Keep release versions in the shipped manifest, independently of the development
workspace's fixed `0.0.0` metadata. Synchronizing an unshipped development version
caused uv lock drift; a dynamic version still required an unwanted build backend.
Only the plugin manifest is a release extra-file target. There is no PyPI publish.

Historical sources:
- [Directory packaging decision](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-06-24-fix-hermes-plugin-packaging/design.md)
- [Development/release version separation](https://github.com/chenwei791129/hermes-usage-hook/blob/f76d291233c7d2ed0f237ebafeb4911142ca7a89/openspec/changes/archive/2026-08-01-eliminate-uv-lock-version-drift/design.md)

Current contract: [installation](../behavior.md#installation-and-deployment) and
[development/release](../behavior.md#development-and-release).
