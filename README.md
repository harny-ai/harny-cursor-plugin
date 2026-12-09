# Harny for Cursor

Harny gives every customer of your app their own AI agent, one that knows that customer and acts for them. This plugin adds the Harny MCP server and one rule to Cursor, so Cursor can use per-user memory that stays accurate as facts change, connected accounts, permitted actions and the action record.

## Use

1. Install the plugin and ask Cursor to add per-user memory to your app. With no key the server offers one tool, `provision_app`, which makes an app and its key with no account.
2. The key goes in your project's secret store as `HARNY_API_KEY`, for your app's code.
3. To let Cursor use the other Harny tools, add `Authorization: Bearer <key>` to the `harny` entry in Cursor's MCP settings.

Setup guide: https://harny.ai/auth.md

## Configuration

None. The server address is `https://mcp.harny.ai` (Streamable HTTP).

## What it runs and sends

It runs no scripts and contains no secrets. When you enable the server, Cursor sends its tool requests to https://mcp.harny.ai.

## Privacy and support

Privacy: https://console.harny.ai/privacy. Terms: https://console.harny.ai/terms. Support: support@harny.ai. License: Apache-2.0.
