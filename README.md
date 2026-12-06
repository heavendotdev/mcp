# Heaven MCP server

Heaven (heaven.dev) gives you persistent Linux virtual machines, called
Computers, with root access. Its hosted MCP server lets an agent create a
Computer, run commands in it, move files in and out, publish its website,
take and restore snapshots, and share it with people.

A Computer keeps its disk and keeps running after the conversation ends.
Computers in a pool share their CPU, memory and storage, and a Computer's
website is private until you open it to others.

## Connect

Add this URL to an MCP client that supports Streamable HTTP and OAuth, and
sign in when it asks:

```
https://heaven.dev/mcp
```

In VS Code, add it to `mcp.json`:

```json
{
  "servers": {
    "heaven": { "type": "http", "url": "https://heaven.dev/mcp" }
  }
}
```

## What it can do

- Create, start, stop and delete Linux Computers
- Run commands and move files in a Computer
- Publish a Computer's website
- Take and restore snapshots
- Share Computers with people

Each tool has a title and says whether it only reads, may destroy something
and reaches outside your account (`readOnlyHint`, `destructiveHint`,
`openWorldHint`), so a client can ask you before it runs one. A command can
run for 30 seconds and returns up to 1 MiB of output.

`https://heaven.dev/mcp?read_only=1` offers only the tools that change
nothing, `?tools=computers,snapshots` only some groups, and
`?purchases=0` nothing that buys or refunds. The
[MCP docs](https://heaven.dev/docs/mcp) list every option, and a local
server that runs through the `heaven` CLI.

## Links

- Docs: https://heaven.dev/docs/mcp
- Pricing: https://heaven.dev/pricing
- Support: https://heaven.dev/docs/support, support@heaven.dev
- Privacy: https://heaven.dev/privacy
- Terms: https://heaven.dev/terms

This repository holds the listing of the hosted server, which runs on
heaven.dev. The server is listed in the
[MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.heaven)
as `dev.heaven/mcp`.
