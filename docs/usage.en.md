# Unbrand usage guide

## Compatibility and installation

Version 0.2.0 was verified offline against DSH Desktop `0.3.0-rc.4`. Settings prefer `remote.models.catalog()` when available and fall back to `remote.session.modelCatalog()` on older hosts. If the catalog is unavailable, you can enter model IDs manually. Users on the older `0.2.2` series may choose 0.1.6 according to their actual host. Unrecognized prompt text passes through unchanged. If the required model interface is missing or already owned by another plugin, Unbrand does not take it over. Standalone Web deployments have not been verified.

These steps install **0.2.0**. If that version is not yet available on npm, use the matching GitHub Release archive.

1. In DSH Desktop, open **Plugins → Add plugin** and enter `dsh-unbrand@0.2.0`. Alternatively, download `dsh-unbrand-0.2.0.tgz` from the [GitHub release](https://github.com/MaRi23333/dsh-unbrand/releases/tag/v0.2.0) and enter its full path without extracting it.
2. Enable the plugin. If prompted to restart, quit DSH from its application menu and reopen it.
3. Open **Settings → Unbrand**, select a model, and save. The change applies to the next request.

To run from source, use Node.js 22.19.0 or later. Run `npm ci --ignore-scripts` in the source directory, then run `dsh plugin --profile desktop add .` with the CLI bundled with Desktop. Keep the directory in place.

## Usage

The model list is empty by default. **Enabling the plugin alone does not change any request.**

In **Settings → Unbrand**, search by model name, ID, or provider, select the models to filter, then click **Save**. Catalog selections match that specific provider route, so identically named models can be selected separately. Saved changes apply to the next model request; a new conversation is not required.

For a model missing from the catalog, open **Model missing? Add it manually** and enter the actual request ID:

| Example rule | Matches |
| --- | --- |
| `vendor/model-a` | Model ID exactly `vendor/model-a`, on any provider |
| `gateway::vendor/model-a` | Provider ID `gateway` and model ID `vendor/model-a` |

Rules are case-sensitive, exact matches with no wildcards. Saved rules remain available when a model disappears from the catalog. Disable filtering or remove all rules and save to leave subsequent requests unchanged.

## Host updates and adaptation

Version 0.1.6 aligns the complete runtime body with its provenance. It preserves wrappers, other context, and closing-tag escaping. During normal prompt assembly it observes only the generated `harness:identity`, `harness:source`, and `app:web-surface` sections. An observed complete factory paragraph can use a full-product-name fallback when its wording changes. The plugin uses the existing prompt assembly and holds observed sections in memory for the lifetime of the plugin.

Code, paths, and other plugins’ paragraphs remain intact. Renamed provenance, redacted or ambiguous bodies, and unobserved new templates in old history are left unchanged. The context viewer and saved history still show the original content. Reload the plugin to use an updated implementation.

## Before you start

- Replaces fixed identity text and designated runtime-location lines. The sandbox notice loses only the product name; permission modes, writable paths and approval instructions are preserved. A leading source heading for the user's global `AGENTS.md` is labeled as user-global; instruction text and project headings stay intact. Precisely neutralizes the 0.3 stock Creator preset persona sentence (preserving the model name and user or deployment custom personas) and the two fixed `DSH` phrases in the default CUA system prompt section (`computer-use:dsh-cua`); never replaces `DSH` generically, leaving `computer-use` skill bodies, tools, paths, and code unchanged. Unrecognized sources or layouts are left unchanged.
- Changes the copy passed to the model adapter, without rewriting stored history. There is no global replacement across user or assistant messages, tool definitions or results, skills, or other plugins' own `system` fields or messages. Plugins that call a model service directly bypass this entry point.
- Does not change request headers, provider routing, permissions, reasoning settings, or cache identifiers. Equal effective input produces stable rewritten content. Enabling or changing rules changes affected request content; provider cache hits are not guaranteed.
- Unbrand only changes the host text described above. Conversations, tool results, and other plugins may still mention DSH, so a model may still recognize the application.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for feedback and development, and [CHANGELOG.md](../CHANGELOG.md) for version notes.

This is an independent community project, with no affiliation with or endorsement by DeepSeek. [Apache-2.0 license](../LICENSE) · [Third-party notices](../THIRD_PARTY_NOTICES.md)
