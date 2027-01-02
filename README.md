<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-acp/main/assets/card.webp" alt="pig-acp — PiG Piglet" width="100%">
</p>

<h1 align="center">pig-acp</h1>

<p align="center">
  PiG Piglet for the Agent Client Protocol (ACP): drive a PiG agent from editors such as Zed.
</p>

<p align="center">
  <a href="https://github.com/Pi-in-Go/pig-acp/actions/workflows/ci.yml"><img src="https://github.com/Pi-in-Go/pig-acp/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"></a>
  <a href="https://pi-in-go.dev"><img src="https://img.shields.io/badge/PiG-pi--in--go.dev-25c99b" alt="PiG: pi-in-go.dev"></a>
</p>

---

`pig-acp` packages the [PiG](https://github.com/Pi-in-Go/PiG) ACP composition ([`piglets/acp`](piglets/acp/README.md)) as a standalone repository with its own CI. It carries the in-session `/acp` command; the ACP entrypoint itself is the companion executable `pig-acp` from the Package [`pigpen/components/acp`](https://github.com/Pi-in-Go/pigpen/tree/main/components/acp).

## Build

Requires Go and a matching `pig` binary.

```sh
pig piglet validate piglets/acp/piglet.yaml
pig piglet build piglets/acp/piglet.yaml --format binary --targets darwin/arm64 --out dist/acp
./dist/acp --version
```

The Piglet Binary does not speak ACP by itself: ACP is JSON-RPC on stdio, so the editor starts `pig-acp` with `--pig` pointing at the built agent (for Zed: `agent_servers`, see [`piglets/acp/README.md`](piglets/acp/README.md)).

## License

MIT — see [LICENSE](LICENSE).

## Trademark

PiG is an independent project inspired by Pi. Pi is a trademark of Earendil Inc. PiG is not affiliated with, endorsed by, or sponsored by Earendil Inc.
