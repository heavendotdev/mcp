# Heaven MCP server

[Heaven](https://heaven.dev) gives coding agents isolated Linux sandboxes.
Run tests in your project and reconnect to the same job after a disconnect.

## Connect your agent

In your client's MCP settings, add a remote server named `heaven`. Choose
**Streamable HTTP** and paste one of these URLs.

| Access | Server URL |
| --- | --- |
| Read-only | `https://heaven.dev/mcp?read_only=true` |
| Choose permissions at sign-in | `https://heaven.dev/mcp` |

Replace any local `hvn mcp` command with the remote URL. If an installed
plugin uses `https://heaven.dev/mcp?purchases=0`, keep that exact address.
Reconnect after migrating from Computers and approve access to your project.

Sign in through the browser, check the client and its return address, then
choose a project where you're a member or owner. Access starts read-only
and includes files and job output. Select **Allow changes** only if the agent
may execute commands, write files and create, stop or delete sandboxes.
Running sandboxes use [project credit](https://heaven.dev/docs/spending).

If you choose **All Projects**, tell the agent which project to use for each
task. Each tool needs the `project` ID unless the server URL already selects
a project. Projects you join or create later need fresh approval.

## Use a project key

If your client requires a [project key](https://heaven.dev/docs/keys),
check the address against **API host** in project **Settings** and store
the bearer token in the client's secret settings. Use the read-only URL to
restrict a broader key. Never paste a key or sign-in code into chat.
See the [MCP guide](https://heaven.dev/docs/mcp) for a sample request.

## Try it

Ask the agent to list your project's sandboxes with `sandbox_list`. This
check is free. An empty list means the connection worked.

With changes allowed, ask the agent to run `uname -s` in a new sandbox.

- Create a sandbox with `sandbox_create`. Follow the ticket using
  `sandbox_status` until the sandbox is running.
- Run the command with `sandbox_exec`. If it is still pending, use the same
  sandbox and job IDs with `sandbox_result` to collect output and exit status.
- Use `sandbox_upload` and `sandbox_download` for files up to 1 MiB.
- Keep files with `sandbox_stop` and boot fresh with `sandbox_start`.
  On a memory-enabled size, use `sandbox_suspend` and `sandbox_resume` to
  keep processes and memory too. Check the [save type](https://heaven.dev/docs/saves#confirm).

Use a unique `operation` ID for each change. If the reply is lost, retry the
same arguments with that ID. Disconnecting does not stop the sandbox.

[Agent setup](https://heaven.dev/docs/agents) · [Project permissions](https://heaven.dev/docs/keys) · [Support](mailto:support@heaven.dev)
