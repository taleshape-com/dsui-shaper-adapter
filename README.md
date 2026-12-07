# DSUI Shaper adapter

![Shaper and DSUI](assets/shaper-x-dsui.jpg)

Connect [DSUI](https://dsui.northgraindata.com) to a [Shaper](https://taleshape.com/shaper) server.
Browse, edit and share dashboards, watch tasks, and run SQL from the DSUI workspace.

The adapter talks to Shaper with an API key and has a single connection method, `api`.
Dashboards are drawn by Shaper's own embed script in an isolated frame, so the reader's browser must reach Shaper.

## Use it

Declare the adapter and a service in `dsui.yaml`:

```yaml
adapters:
  shaper:
    source: git
    repository: "git+https://github.com/taleshape-com/dsui-shaper-adapter"
    # Optional: a release tag or a commit. Without it DSUI builds main.
    ref: main

services:
  - id: shaper
    adapter: shaper
    name: Shaper
    connection:
      method: api
      baseUrl: http://shaper:5454
      apiKey: ${SHAPER_API_KEY}
      # Only when the browser reaches Shaper at another address.
      publicUrl: https://shaper.example.com
```

See the [DSUI Shaper guide](https://dsui.northgraindata.com/docs/integrations/shaper) for what a key can and cannot do.

## Develop

```sh
bun install
bun run typecheck
bun test
```

The adapter is built with the [DSUI Adapter SDK](https://dsui.northgraindata.com/docs/adapter-sdk/overview).
Imports of `@northgraindata/dsui-ui` resolve to the copy of the UI that ships inside the SDK package, through `paths` in `tsconfig.json`.

## License

Apache-2.0
