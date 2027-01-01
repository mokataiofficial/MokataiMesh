<p align="center">
  <img src="assets/logo.png" width="96" alt="Mokatai Mesh logo">
</p>

# Mokatai Mesh

A self-hosted mesh VPN: a private network you run yourself that links all
your devices, wherever they are. Built on WireGuard. No account, and no
telemetry in the software.

**[Website](https://mesh.mokatai.io)** ·
**[Download](https://mesh.mokatai.io/download/)** ·
**[Setup guide](https://mesh.mokatai.io/setup/)** ·
**[Quickstart](https://mesh.mokatai.io/quickstart/)** ·
**[How it works](https://mesh.mokatai.io/how-it-works/)**

> **Open beta.** Expect rough edges, and tell us about them in the
> [issues](../../issues).

## What this repository is

Mokatai Mesh is **closed source**. This repository holds no source code. It
is the public place to:

- **report a bug or ask for a feature**, in the [issues](../../issues);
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

WireGuard is a registered trademark of Jason A. Donenfeld.
