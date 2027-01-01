<p align="center">
  <img src="assets/logo.png" width="96" alt="Mokatai Mesh logo">
</p>

# Mokatai Mesh

A self-hosted mesh VPN: a private network you run yourself that links all
your devices, wherever they are. Built on WireGuard. No account, and no
telemetry in the software.

**[mesh.mokatai.io](https://mesh.mokatai.io)** ·
**[Download](https://mesh.mokatai.io/download/)** ·
**[Setup guide](https://mesh.mokatai.io/setup/)** ·
**[Quickstart](https://mesh.mokatai.io/quickstart/)** ·
**[How it works](https://mesh.mokatai.io/how-it-works/)**

> **Open beta.** Expect rough edges, and tell us about them in the
> [issues](../../issues).

## What this repository is

Mokatai Mesh is **closed source**, so this repository holds no source code.
It is here so the project has a public home. Suggestions are always welcome:
if something should work differently, say so in the [issues](../../issues)
and it will be read.

It is the public place to:

- **report a bug or ask for a change**, in the [issues](../../issues);
- **read what each version changed**, in the [changelog](CHANGELOG.md);
- **read the licence** ([LICENSE](LICENSE)) and the notices for the
  open-source components the software bundles
  ([THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

The software itself is free to download from
[mesh.mokatai.io/download](https://mesh.mokatai.io/download/).

## What it does

- One machine runs the **coordinator**. It keeps the list of devices, gives
  each one an address on the mesh, and relays traffic when two devices
  cannot reach each other directly.
- Every other machine runs an **agent**, which holds that device's WireGuard
  tunnel. Devices connect directly when they can and through the coordinator
  when they cannot, so a device behind carrier-grade NAT or a hotel network
  still works.
- You add a device with an **invite**: a link or QR code made in the
  coordinator's admin page.
- **Access rules** by tag, protocol and port, enforced on the coordinator.
- **`.mesh` names** for every device, **file transfer** between devices, and
  **subnet routes** to reach a network behind a device.
- **More than one coordinator**, with automatic election of a new leader
  when one stops.
- **Updates from the admin page**: nothing installs without you, and every
  file is checked against its SHA-256 first.

There is no Mokatai account and no Mokatai server in the path. The only thing
your mesh asks us for is new versions of the software.
[How it works](https://mesh.mokatai.io/how-it-works/) has the details,
including the current limits.

## Install

The [setup guide](https://mesh.mokatai.io/setup/) walks through a first mesh
step by step. In short, on a Linux machine that stays on:

```bash
# the coordinator
curl -fsSL https://mesh.mokatai.io/install.sh | sudo bash -s -- --coord
```

Then create an invite in the admin page and open it on each device. Installers
for every platform are on the
[download page](https://mesh.mokatai.io/download/).

| | Linux | Windows (64-bit) | macOS (Apple Silicon) | Phones |
|---|---|---|---|---|
| Coordinator | x86-64, 64-bit ARM, 32-bit ARM | yes | no | no |
| Device | x86-64, 64-bit ARM, 32-bit ARM | yes | yes | through the WireGuard app |

A Raspberry Pi 3, 4, 5 or Zero 2 W can be the coordinator.

## The work so far

The code is private, but the work behind it is not a secret. As of v0.30.0,
the first open beta:

| | |
|---|---|
| First commit | 21 April 2026 |
| Commits | more than 1,100 |
| Tagged versions | 31, from v0.14.4 (30 April 2026) to v0.30.0 (31 December 2026) |
| Program code | about 65,000 lines of Go, plus the admin page and apps |
| Tests | about 78,000 lines, 1,755 test functions |

<details>
<summary>Every tagged version, by month</summary>

| Month | Versions |
|---|---|
| April 2026 | v0.14.4, v0.15.0 |
| May 2026 | v0.15.1, v0.16.0 to v0.16.5, v0.17.0 to v0.17.5 |
| June 2026 | v0.20.0, v0.20.1 |
| July 2026 | v0.20.2 to v0.20.8, v0.21.0, v0.21.1, v0.22.0 |
| August 2026 | v0.22.1 |
| September 2026 | v0.22.2 |
| December 2026 | v0.22.3, v0.30.0 |

v0.22.4 to v0.22.8 went to testers only; their changes are in v0.30.0.

</details>

What each version changed is in the [changelog](CHANGELOG.md).

## Reporting a bug

Open an [issue](../../issues/new/choose). It helps to say:

- the version (**Settings** in the app, or `mesh --version`);
- the operating system of the device and of the coordinator;
- what you did, what you expected and what happened.

Before you paste a log or a screenshot, remove **invite links, the admin
token, and public IP addresses**. Issues here are public.

**Security problems do not belong in a public issue.** See
[SECURITY.md](SECURITY.md).

For anything else: [support@mokatai.io](mailto:support@mokatai.io).

## Licence

Mokatai Mesh is proprietary software from Mokatai LLC, under the agreement in
[LICENSE](LICENSE) (also at
[mesh.mokatai.io/license](https://mesh.mokatai.io/license/)). The licences in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) apply only to the bundled
components they name.

Mokatai Mesh is a [Mokatai](https://mokatai.io) product.

WireGuard is a registered trademark of Jason A. Donenfeld.
