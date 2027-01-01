<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-acp/main/assets/card.webp" alt="pig-acp — PiG Piglet" width="100%">
</p>

# acp

PiG as an agent for editors that speak the [Agent Client Protocol](https://agentclientprotocol.com) (ACP), such as [Zed](https://zed.dev). A Go port of [pi-acp](https://github.com/svkozak/pi-acp) by Sergii Kozak (MIT). See the Package [`components/acp`](https://github.com/Pi-in-Go/pigpen/blob/main/components/acp/README.md) for the protocol coverage, the limits and the evidence.

**Source only, not a published release.** No Piglet Binary is published and no remote install command exists yet.

This Piglet selects the Go extension of the Package: `/acp` prints how to point an editor at the running agent. The ACP entrypoint itself is the companion executable `pig-acp`. ACP is JSON-RPC on stdio, and a fused extension must not write protocol bytes to the host's stdout, so the editor starts `pig-acp`, which starts this agent in RPC mode. There is no one-command Binary yet: see [`RELEASE-BLOCKERS.md`](https://github.com/Pi-in-Go/pigpen/blob/main/RELEASE-BLOCKERS.md).

```sh
pig piglet validate piglets/acp/piglet.yaml
pig piglet build piglets/acp/piglet.yaml --format binary --targets <os>/<arch> --out dist/acp
# the editor runs (Zed: agent_servers, see components/acp/README.md):
pig-acp --pig dist/acp
```

The Piglet Binary works as the `--pig` target: `pig-acp --pig <dir>/acp`.

`discovery` keeps the user's and the workspace's extensions, skills and prompt templates, so the editor session behaves like a terminal session.

## Layout

```text
piglet.yaml     authored composition, input to staging
catalog.json    presentation metadata
https://github.com/Pi-in-Go/pigpen/tree/main/components/acp the Package: extensions/acp (Go extension) and extensions/acp/cmd/pig-acp (companion)
```
