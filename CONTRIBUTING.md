# Contributing

Thanks for helping. This guide covers every Busybody repository that doesn't
have its own.

The code that runs in your network, the
[agent](https://github.com/busybody-dev/agent), is open source. The hosted hub
isn't, but we still want its bug reports and ideas. See
[where to send them](https://github.com/busybody-dev/.github/blob/main/SUPPORT.md).

**Found a security problem?** Don't open an issue or a pull request. Follow the
[security policy](https://github.com/busybody-dev/.github/blob/main/SECURITY.md).

## Reporting a bug

Search the open issues first. If yours is new, tell us:

- what you did, what you expected and what happened
- the agent version, and how you run it (Docker, Kubernetes, VM)
- your config and the relevant logs

Issues are public, so check
[what to remove before you post](https://github.com/busybody-dev/.github/blob/main/SUPPORT.md#before-you-post).

## Suggesting a change

Small fixes, such as typos, docs and clear bugs, can go straight to a pull
request.

For anything bigger, open an issue first. That includes new decoy types, new
config options, new dependencies and any change to what the agent sends to the
hub. We'd rather talk it over early than turn down finished work.

## What the agent must keep doing

People run the agent inside networks they need to protect, so a change can't
break these:

- **Outbound HTTPS only.** Apart from the decoys, nothing listens. There is no
  management port.
- **Heartbeats and hits, nothing else.** The agent sends no other data about
  the network or its host.
- **No amplification.** UDP decoys stay silent, so nobody can use them to
  attack someone else.
- **All decoy input is hostile.** Record it, but never run it or trust it.

## Pull requests

- Keep each one to a single change, and say why it's needed.
- Add or update tests when behavior changes, and docs when users will notice.
- Make sure you have the right to submit the work. It's licensed under the
  license of the repository you're contributing to, which for the agent is
  Apache-2.0.

Everyone taking part is expected to follow the
[code of conduct](https://github.com/busybody-dev/.github/blob/main/CODE_OF_CONDUCT.md).
