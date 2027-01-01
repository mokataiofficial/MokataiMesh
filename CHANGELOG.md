# Changelog

All notable changes to Mokatai Mesh are documented here. Versions follow
the `vMAJOR.MINOR.PATCH` tags in git.

## v0.30.0

The first open beta release. It has the same code as v0.22.8, with the
version number raised: everything listed under v0.22.3 to v0.22.8 below is
in it. Devices and coordinators on any v0.22 version update to it in the
usual way.

## v0.22.8

### Added
- **"Create a new network" lets you choose the mesh's address range** (#37),
  on Windows and Linux. It is under **Advanced** in the first-run setup,
  filled with 10.77.0.0/24, so the usual setup is still one field and one
  click. Change it when the computer is also a device of another mesh on
  that range, or when your home network uses it: any private range ending in
  `.0/24`. The form refuses a range one of the computer's own networks is
  on, and when that is the default it opens **Advanced** with a free range
  filled in. The range is saved as `MOKATAI_MESH_NETWORK_CIDR` in
  `coordinator.env`, which can also be written by hand before the setup; a
  new Windows install has the line ready, with a `#` before it. With a value
  it cannot use, the coordinator does not start and the log says why.
- **A coordinator that joins a mesh takes that mesh's address range** (#37).
  It learns it when it redeems its invite and saves it, and asks again at
  every start. A coordinator that was given another range by hand is
  refused, in the form and at its start, with a message that names both
  ranges: a joiner can no longer end up on another range than its mesh.
- **A second coordinator is refused when its endpoint is already another
  coordinator's** (#64). Set up behind the same router as the first, a
  coordinator could be given the same public address and ports, and the mesh
  then had two coordinators advertising one address. "Join an existing
  network" now answers with what to do: enter the same address with another
  port and forward it on the router, and give it its own API port
  (`MOKATAI_MESH_LISTEN`). The invite is not used up, so the corrected form
  can be sent again. Settings refuses the same change later. The same
  address with another port is fine. A coordinator already running this way
  still starts, with a warning in its log.
- **`mesh status` prints what state a device or a mesh is in, and why.** On a
  device it prints the agent's state, a headline and each finding with its
  probable cause, what to do and the facts behind it, as plain text that can
  be pasted into a message to an admin. On a coordinator host it prints the
  same for the whole mesh (`sudo mesh status`; `--agent` is the device when
  both run there, `--url` and `--token` reach a coordinator elsewhere).
  `--json` prints the diagnosis as JSON. The exit status is 0 when everything
  works or nothing is expected to be connected, 1 when something needs
  attention, 2 when it is down and 3 when no status could be had, with the
  reason in plain words: the service is not running, the token was refused,
  the token file needs root. With an agent or a coordinator older than
  v0.22.8 it prints the state it can tell and says that the reasons need the
  update.

### Changed
- **`mesh tui` says what is wrong and why at the top of the Status tab**, in
  both modes: the state in a word (OK, WARN, DOWN, IDLE) with a headline,
  then each finding with its probable cause and what to do. `d` opens the
  details, with the facts behind each cause. In a small terminal the state
  stays and the findings make room for the rows; `d` shows them all. A
  device that was removed from its mesh or switched off now says so in the
  handshake row, which used to be empty. On the coordinator, the warning
  about coordinators sharing a mesh IP is not shown a second time when a
  finding says it. With an agent or coordinator older than v0.22.8 the tab is
  as before.
- **The `mesh` admin commands say a connection failure in a sentence**: the
  name cannot be looked up, nothing is listening, nothing answers, or the
  secure connection failed, with the error itself on the next line.
- **The Windows coordinator's admin page opens in its own window** (#37),
  not in the browser: the Start-menu entry and the installer's last page
  start `mokatai-mesh-admin.exe`, as on Linux. It is installed with the
  coordinator and updated with it from the Updates page. On a PC without
  Microsoft Edge WebView2 the page opens in the browser as before.
- **A coordinator started with `--cidr-prefix` and no `--coordinator-ip`
  takes the first address of that range**, not 10.77.0.1.
- **The coordinator reads `MOKATAI_MESH_NETWORK_CIDR` on Linux too**, as the
  default of `--network-cidr` and `--cidr-prefix`. A flag still wins, and one
  of the two flags given alone now sets the other, so they always name the
  same range; before, `--network-cidr` alone still handed out 10.77.0.x.
- **A start on another range than the mesh's devices have is refused**, with
  the reason in the log. Before, a coordinator whose range was changed after
  devices had joined started, kept the old addresses and gave new devices
  addresses of the new range, which the old ones could not reach.
- **The admin page's Overview shows the animated mesh logo as its status**,
  as the device app does: green when all is well, yellow for a warning, red
  when the mesh is down, grey when there is nothing to show yet. It was a
  tick, a warning sign or a cross.
- **The admin page's Overview says what is wrong, the likely cause and what
  to do** (#36, #64). The coordinator now works this out itself and the page
  shows it: one card per problem with the cause and the fix, and the facts
  behind it under **Details**. A guess is worded as one ("Most likely…", "It
  could be…"). Examples: "hq-2 reaches this coordinator, but this one cannot
  reach it. Most likely both are behind the same router and it does not let
  machines inside use its public address (no NAT loopback)"; "hq-1 and hq-2
  both tell devices to dial 203.0.113.7:51820"; "No coordinator is leading,
  so nothing can be changed… Bring hq-2 and hq-3 back, or evict them on
  Cluster"; "Address change in progress: 2 devices still on the old values";
  "nas offers 192.168.50.0/24, but nobody approved it"; "Route 192.168.50.0/24
  goes through nas, offline for 3 hours". Things worth knowing that need no
  action (devices too old to follow an address change, a mesh closed by its
  first allow rule, a device that leaves a route out) are in a quieter list
  and leave the logo green. The logo is red only when traffic is stopped and
  the cause is known or likely: a closed WireGuard port is red when two or
  more devices are affected and yellow with one, "No coordinator has checked
  in" is yellow, and so is a route nobody approved. An open address change
  is no longer reported as a closed WireGuard port. A coordinator says
  nothing in its first minute after a start. Scripts can read the same from
  `GET /admin/diagnosis`.
- **A device's window on the admin page shows what stands out about it**: the
  problems that name it, a route it leaves out and why, an update it refused,
  or that it does not update itself. **Routes** says in a sentence which
  device does not use a route and why, not only in a tooltip. **Updates**
  explains the common errors of a check or an install in a sentence (the
  update address cannot be reached from the server, is not HTTPS, does not
  answer with a release list, the checksum does not match, the build is for
  another CPU type) and keeps the raw error under **Details**.
- **The device app says what is wrong, why and what to do.** Until now a
  device without a tunnel showed one of two sentences and the same five
  "Things to check" whatever had happened. The agent now keeps how each
  coordinator address answered (not found, refused, no answer, an error and
  its text) and works out the reason itself; the Dashboard shows its
  headline under the logo and one card per problem with the cause, what to
  do and the facts behind it under **Details**. A guess is worded as one.
  Examples: "The server at 203.0.113.7 is on, but the coordinator on it does
  not answer. Most likely the coordinator program is not running (port 8443
  refused the connection)"; "The coordinator answers, but its WireGuard port
  (UDP 51820) does not… try another network, such as a phone hotspot";
  "The name of your coordinator, vpn.example.com, cannot be looked up";
  "Your coordinator came back with a new key. This device switches to the
  new key at 14:32"; "This device's own network uses the mesh's addresses";
  "Replies reach this PC, but Norton 360 may be blocking them". Things that
  need nothing done (a route this device leaves out because its own network
  has those addresses, an update it did not install, updates switched off)
  are in a closed **Good to know** list and leave the logo green. The logo
  is never green while the agent says traffic is stopped, and turns amber
  when something needs a look. Nothing is said in the first minute after a
  start, after the connection is switched on, or after the computer wakes.
  An agent before v0.22.8 gets the former texts. The same is on the agent's
  local `/status` as `diagnosis` (`state`, `headline`, `findings`).
- **A device an admin switched off is no longer told that it was removed.**
  The coordinator answers a deleted device and a disabled or expired one
  differently, and the agent treated both as a removal: the app said "An
  admin removed this device… ask them for a new invite" to a device that
  only had to be enabled again. It now says "An admin switched this device
  off, or its access expired… Ask your admin to enable it. You do not need a
  new invite", and keeps "Removed" for a device the coordinator no longer
  knows. `removed` on `/status` is no longer set for a disabled device.
- **A join that fails says why in plain words**: "This invite has expired.
  Ask your admin for a new one", "This invite was already used", "Could not
  reach the coordinator at 203.0.113.7 named in this invite", in place of
  `enroll: enroll failed: 401 Unauthorized: invite expired`, which is still
  there under **Details**. The join screen of `mesh tui` shows the same
  reason, with the cause, what to do and the raw error after them. File
  transfers do the same for the refusals they
  know (not the user signed in at this computer, a transfer that is gone, a
  file too large, a coordinator out of reach) in a card that stays on the
  Transfers page until the next try. The agent's log says the reason too
  when the invite the service was started with is refused.

### Fixed
- **A device goes back to its previous version when an update runs but never
  reaches a coordinator** (#19). Until now it went back only when the new
  version kept dying; one that stayed up and could not poll, or hung, kept the
  device off the mesh until someone reinstalled it. Now, when a coordinator
  of the device has answered on the network for ten minutes and none has
  answered the new version, the device puts the previous version back, does
  not install that build again and tells its coordinator, which holds the
  push. A device that is offline or asleep, or whose coordinator is down, is
  left alone: no coordinator answers there either. On Linux and macOS the
  check also runs outside the new version, in a process the old one starts
  before it hands over, so a version that hangs is undone too; this needs no
  reinstall, and works from the first update *after* v0.22.8. Windows has
  the check inside the new version only. Coordinators before v0.22.4 cannot
  be asked, so their devices behave as before.
- **On Linux, no subnet route can take a device's own connection to its
  coordinator any more** (#61). The agent marks its own WireGuard and API
  connections and keeps subnet routes in a routing table of their own (mark
  and table 12365), which marked connections do not use. A route that
  contains the coordinator's address now works on a Linux device: other
  programs reach that address through the mesh, the agent itself does not.
  Before, the device refused such a route. It still does on Windows and
  macOS, on a Linux system with strict reverse-path filtering, and when the
  agent finds that it loses its coordinator with the route in use. Routes
  from an older version move to the new table at the first update; stopping
  or uninstalling the agent removes the table and its rule. To keep the old
  behaviour, put `MOKATAI_MESH_NO_POLICY_ROUTING=1` in
  `/etc/mokatai-mesh/agent.env` and restart the agent.
- **A device fails over to another coordinator when it reaches that
  coordinator only over WireGuard** (#15). Until now a device whose
  coordinator's machine went down moved to another coordinator only if that
  one's web (API) port was reachable from outside the tunnel; with only UDP
  51820 forwarded it waited for its own coordinator for good. It now tries
  each other coordinator over WireGuard directly and moves to one that
  answers. The same happens when its coordinator's program has been stopped
  for 90 seconds while the machine is still up.
- **A device no longer moves to a coordinator whose WireGuard port it cannot
  reach** (#15). When its own coordinator restarted, a device could move to
  another coordinator that answered on its API port only, and stay there
  with a dead tunnel. It now checks that coordinator's tunnel first, and
  keeps its own while that one still works.
- **A device keeps the coordinators it knows when its coordinator stops
  listing them** (#15). A coordinator lists only the others it heard from in
  the last minute, so after a network split or a rolling outage a device
  could be left with nobody else to ask. Coordinators that drop out of the
  list are kept for 7 days as a last resort.
- A device whose coordinator is down no longer dials every other coordinator
  every 5 seconds: one at a time, and one that does not answer is tried again
  after 20 seconds, then 40, up to 5 minutes (#15).
- **A direct path to a subnet router no longer goes up and down when the
  router's own address is inside the route it carries** (#62), for example a
  router at 192.168.1.10 that carries 192.168.1.0/24 and is reached at that
  address from another network. With the route in use, the device's
  WireGuard packets to the router followed the route into the tunnel and
  went nowhere: the direct path was lost, the route was taken out, the path
  was found again, and so on, about every 24 seconds (measured on Linux
  without the socket mark, which is how Windows and macOS work). Such a
  device now keeps the direct path and leaves that one route out for good;
  the network in it is reached outside the mesh, as the router's address in
  it already is. The Routes page names the device for the route with the
  address and says it is the address the device reaches the route's own
  router at. The device says the same in its own diagnosis, with the
  router's name, and the admin page lists it among the things to know. A
  Linux device with the socket mark of #61 was not affected and uses the
  route. If its direct path is still lost right after such a route goes in
  (a firewall that drops the router's answers), it leaves the route out for
  15 minutes, then twice as long each time, up to 4 hours, and its diagnosis
  says for how much longer. Devices on the
  router's own LAN were not affected either: they reach that LAN locally and
  refuse the route as before. A coordinator older than v0.22.8 shows the
  device as refusing the route without the address.
- **A Windows coordinator that joined a mesh could not take part in an
  election** (#37). Saving the election term failed with "Access is denied",
  because Windows cannot sync a folder to disk. It restarted once at its first
  sync and then logged the error at every attempt.
- **On Windows, large packets through the mesh were lost** (#63). The
  device's mesh adapter was left at the Windows default MTU of 65535, not
  1420, so Windows did not cut large packets down to what the tunnel
  carries. Measured on Windows 11: a packet over about 2,000 bytes (a
  `ping -l 4000`, a large UDP datagram) never left the PC, with only
  "short buffer" in the log, and one between 1,421 and about 2,000 bytes
  went out too big for a normal network and had to be split on the way,
  which many routers refuse. Downloads and most web traffic were not
  affected when the other end had the right MTU, because the two ends agree
  on a packet size first; between two Windows devices neither end had it,
  so a large transfer could stall (this last case was not measured). The
  agent now sets 1420 for IPv4 and IPv6 when it brings the adapter up. The
  Windows coordinator already did so for IPv4 and now does for IPv6 too.

- **A Windows device that routes a subnet now translates addresses on any
  Windows** (#60). Until now it asked Windows for a NAT with `New-NetNat`,
  which only exists where the Hyper-V networking feature is installed. On a
  plain Windows 10/11 that failed, so devices on the routed network got the
  mesh's packets but could not answer them, unless that network's router had
  a route back to the mesh. The agent now does the translation itself: for
  TCP, UDP and ping to an approved subnet it connects from the PC's own LAN
  address and passes the answers back into the mesh, so the LAN needs no
  return route, as with a Linux router. It needs no Windows feature and
  changes nothing on the PC beyond the per-adapter forwarding it already
  turned on and still turns back off. Measured on Windows 11 Pro without
  Hyper-V: before, ping, HTTP and UDP through the router all timed out;
  after, all answered, including 20 downloads at once and a UDP answer
  larger than one packet. A NAT an older agent made on a PC with Hyper-V is
  removed at the first start. `--snat=false` still turns translation off.
  Other protocols (GRE, ESP and so on) and fragmented packets from the mesh
  are forwarded without translation, as before; a refused TCP port is
  reported as refused after about two seconds, because Windows tries a
  refused connection three times.

## v0.22.7

The coordinator runs on Windows, Linux has one download per program, and a
coordinator can change its address, port or key without stranding devices.

### Added
- **The coordinator runs on 64-bit Windows** (#37). Tick "Coordinator: host a
  mesh on this PC" in setup.exe. It runs as the service
  MokataiMeshCoordinator, is managed in the browser, and keeps its settings
  and database in `C:\ProgramData\Mokatai Mesh\coordinator`. It forwards
  between devices and applies the access rules inside its own program, with
  the same rules as a Linux one, and can share a cluster with Linux
  coordinators. It updates itself from the Updates page (manifest key
  `coord_windows_amd64`) and goes back by itself when a new version does not
  stay up. Not on a Windows coordinator yet: the admin window, Install from
  file, answering on a former mesh IP, and routes from the coordinator PC
  itself to routed subnets.
- **One Linux download per program** (#39). A single agent package and a
  single coordinator package each hold the builds for x86_64 (with and
  without the app window), 64-bit ARM and 32-bit ARMv7. The installer checks
  the machine, installs the one that fits and says which it picked.
  `--headless`, `--desktop` or `--variant NAME` choose a build yourself;
  `--print-choice` shows the choice without installing. The packages are
  `.tar.xz` (unpack with `tar -xf`). Updates are unchanged: installed agents
  and coordinators keep downloading only their own small build.
- **A coordinator's public endpoint can be a DNS name** (#13), for example
  `vpn.example.com:51820`. Devices on v0.22.7 keep the name, look it up again
  within seconds when the coordinator stops answering, and follow it to its
  new address. This is the fix for a home connection whose public IP changes.
  Older devices are sent the name's current address instead. Update every
  coordinator to v0.22.7 before saving a name.
- `MOKATAI_MESH_API_ENDPOINT` in `coordinator.env` sets the API address
  devices are given (#13).

### Fixed
- **A changed WireGuard or web (API) port no longer strands devices** (#14).
  The coordinator keeps answering on the old port, and Settings shows
  "Address change in progress" with the devices still on the old value. It
  ends by itself when the list is empty, or with one click. Behind a router,
  keep forwarding the old port until the list is empty. The confirmation
  before saving now names the devices the change can cut off.
- **A device recovers when its coordinator comes back with a new WireGuard
  key** (#17), or when another coordinator answers at that address. It takes
  the new key after 3 minutes without an answer from the old one. Agents
  older than v0.22.7 and stock WireGuard devices do not follow a new key:
  restore the key file or enrol them again.
- **A coordinator whose `server-keys.json` is missing while its database has
  devices refuses to start** and names them, instead of making a new key
  without a word (#17). Put the file back, or start once with
  `--new-server-key` (`MOKATAI_MESH_NEW_SERVER_KEY=1`) and remove that
  setting afterwards. Keep `server-keys.json` and `node-id` with the database
  when you back up, move or rebuild a coordinator.
- **An approved subnet route can no longer cut a device off from its
  coordinator** (#21). A device does not use a route that contains the
  address it reaches its coordinator at, and a coordinator does not install
  a route that contains the address of a device or coordinator it is
  connected to. The Routes page says when a route is refused for this reason.
- On a mesh network wider than /24, a desktop agent that learns of a
  coordinator address inside the network restarts once to narrow its
  interface (#21).
- **Coordinator mesh IPs at start-up** (#27). A coordinator that joins during
  an election asks for its mesh IP again for up to about 28 seconds instead
  of keeping 10.77.0.1. One that lost its saved mesh IP and finds no leader
  starts on its registered address. Every coordinator names the same keeper
  of a shared address, and a new leader waits 17 seconds before handing out
  addresses.
- An agent no longer exits, or fails every poll, when a coordinator endpoint
  cannot be dialled (#13). Agents stop polling a coordinator at an address
  or port it has left once the advertised one answers (#14).
- A listen address written as `0.0.0.0:8443`, `host:port` or left empty now
  gives a correct API URL (#13, #14).
- A coordinator's start no longer makes the leader's log show
  `replication: coord_upsert -> … 403 Forbidden` (#27).

## v0.22.6

Made for the open beta: Mokatai Mesh leaves other VPNs on the same computer
alone, received files land where you expect them, and the places where a new
user got stuck now say what to do.

The fixes below were added to v0.22.6 after its first tester build.

### Security
- **A stopped coordinator no longer opens a closed mesh** (#31). Stopping or
  restarting the service deleted the access rules while the server kept
  forwarding between its devices, so devices that a rule kept apart could
  reach each other until it was back. The rules now stay loaded while it is
  down, and a starting coordinator loads the rules it last knew before
  anything else.
- **Another user on a shared computer can no longer read your waiting files**
  (#52). The agent's local address answers every account on the computer;
  file transfers now answer only an administrator and the user signed in at
  the desktop, on Linux and Windows. On a server without a desktop,
  `mesh send`, `mesh transfers` and `mesh accept` now need `sudo`. macOS is
  not covered yet.
- **File names and device details from other devices are cleaned** (#24). A
  control character in a sent file's name (an escape sequence, a line break,
  a tab) becomes `_` in every list and in the saved name, on every system. An
  OS, version, architecture or flavor that a device reports is kept only when
  it looks like one.
- **The audit log cannot be flooded** (#24). One source's refused requests
  are recorded ten times a minute, and a device can change its key six times
  a minute.
- **`mesh` and `mesh tui` no longer print a server's text raw** (#29): errors,
  both footers and the peer and rule tables drop escape sequences.

### Fixed
- **An update that starts and then keeps dying is undone by itself** (#19).
  Until now only a build that could not start at all was refused; one that
  started and crashed was restarted for good, never reached a coordinator and
  so could never be sent a fix. The third start in a row without an answer
  from a coordinator now puts the previous agent back, and that agent does
  not install the same build again. The desktop app is not put back with it.
- **Direct connections between two devices were torn down and rebuilt at
  every check-in with the coordinator** (#34), every 30 seconds. They keep
  their session now, and a direct path that had just been proven is no longer
  thrown away by a check-in at the wrong moment.
- **A new direct path carried no traffic for up to five seconds** (#34): each
  device switched to it at its own tick, and in between the two could not
  reach each other. It now carries traffic as soon as it is established.
- **A device that moved to another coordinator kept the previous one
  connected** in the background until its next check-in (#23). A check-in and
  the connection monitor can also no longer undo each other's change, and a
  device paused in the middle of a check-in stays disconnected.
- **A coordinator address set by hand on a device, once it stopped working,
  was tested again every five minutes** and cost 15 to 20 seconds of
  connection each time (#23). It is now forgotten when it fails while one of
  the coordinator's own addresses works; set it again once it works.
- **Resume did not bring the tunnel back** on a device that reaches its
  coordinator only through the tunnel (#23): pausing removed the coordinator
  and only an answered request put it back, which needs the tunnel. The device
  stayed off until its agent restarted. Resume now reconnects at once.
- **Subnets reached through a coordinator dropped out for up to 30 seconds**
  whenever the agent changed its coordinator's address or key between two
  polls (#23).
- **A second coordinator could not start once the one it joined through was
  gone** (#16). At every start it asked that one coordinator for a copy of
  the mesh and stopped when it got no answer, so with the first coordinator
  switched off or moved, a restart of the second took its devices down too.
  It now asks every coordinator it knows, and when none answers it starts
  from its own database, which the next election brings up to date. It also
  no longer takes a copy with no devices over its own: a rebuilt coordinator
  used to empty the ones that joined through it.
- **A new leader could undo a key change, a rename or a route approval**
  (#32). When coordinators elect a leader it merges what each of them holds;
  one that had missed a change sent its old copy, and the old copy won. A
  device could be cut off by its old key coming back, and an approved route
  go back to pending. Changes now carry the time they were made and the newer
  one is kept. Coordinators before this version send no time; with them the
  merge works as before.
- **A leader cut off from the other coordinators kept leading** (#22). In a
  mesh of three or more coordinators it now stops within about three seconds
  of losing contact with the majority: it refuses changes and no longer
  removes the coordinators it cannot reach. A network split used to end in
  two separate clusters that had forgotten each other; now the coordinators
  find each other again when it ends and agree on one leader.
  - If most coordinators of such a mesh are lost for good (two of three at
    once), the survivor keeps devices connected but accepts no changes until
    an admin evicts each dead one on the Cluster page. Coordinators lost one
    after another are still removed by themselves.
  - A mesh with two coordinators behaves as before: when one goes down, the
    other keeps leading and accepting changes.
- **A deleted device, rule or route could come back** (#16). A coordinator
  that was off when it was deleted handed it back at the next election, and a
  removed device was accepted again. Every delete is now recorded on each
  coordinator, travels with the copy coordinators exchange, and is honoured
  when a new leader merges the others' state, when a coordinator starts, and
  when the leader brings a returning coordinator up to date.
- **A joined coordinator wiped its devices, rules and routes at every start**
  to load another coordinator's copy (#16), so a source that was behind took
  newer rows away. It now merges the copy into its own database. It still
  takes the copy whole at its first start, from a coordinator on an older
  version, or after about 90 days off.
- **A coordinator that had been off served old data until the next election**
  (#16). The leader now sends it the current devices, rules, routes and
  settings as soon as it is back, and removes what was deleted while it was
  away, as long as a coordinator that saw the delete is still running.
- **Restart, Settings, token rotation and updates were refused on a
  coordinator whose join URL was down** (#16). It starts from its own database
  now, so they go ahead. They are refused only when its database is
  incomplete and no other coordinator can give it a copy.
- **A device that left the mesh stayed in the device list** (#25) until an
  admin deleted it. It now tells its coordinator, which removes it at once, so
  its name and address are free again. A coordinator before this version
  keeps the entry as before.
- **Joining with a single-use invite whose name was taken failed** with a
  database error (#25). The device now gets the next free name (`name-2`).
- **A used invite left in a service or container** made the agent join again
  after a leave, or stop at every start (#25). After a leave the agent now
  stays out, and an invite the coordinator refuses no longer stops it: it logs
  the refusal and waits for a join from the app or `mesh tui`.
- **The hold on a removed coordinator's name was lost at a restart** (#25). It
  now lasts its seven days, and the Cluster page and `mesh tui` mark a
  coordinator whose name a device is also using.
- **Install from file trusted the file's name** (#26). The guard that keeps a
  coordinator with its own mesh IP off versions before v0.22.3 now asks the
  coordinator program inside the uploaded file for its version. A renamed old
  package, or one whose program does not answer, is refused before anything
  is installed.
- **A cancelled Push to mesh could come back after a leader change** (#26).
  Each start and cancel is now numbered in the coordinators' heartbeats and
  the newest wins.
- **The rollout display was stale** (#26): a coordinator already on the pushed
  version showed "Triggered — awaiting restart" and now shows Converged; a
  coordinator that stopped leading kept its old list; and the advert count is
  now labelled as this coordinator's own.
- **After an update a Windows device ran two agents at once** (#19): the
  updated agent started a copy of itself and the service manager restarted
  the service as well, both with the same key. The service now only exits and
  is restarted, which leaves the tunnel down for about five seconds.
- **Every coordinator update left about 30 MB behind for good** (#26): the
  unpacked files of each version. Only the installed version and the one it
  replaced are kept now, and the Updates page names the previous version
  beside Rollback, which it never did.
- **A package for another kind of CPU could be installed** on a server
  without `readelf`, and on an ARM coordinator whose manifest lacked its own
  entry (#26). Both installers now read the CPU type from the file itself,
  and the updater no longer falls back to the x86 package on ARM.
- **Rollback was refused on every coordinator with a mesh IP of its own**,
  also when the previous version was new enough to keep that address (#26).
  The coordinator now asks the previous program which version it is, and
  refuses only one before v0.22.3.
- **The Windows agent turned IPv4 forwarding off on every network adapter**,
  every 30 seconds, on any device that is not a subnet router, and on for
  every adapter on one that is (#12). That could break Internet Connection
  Sharing, a hotspot, a router VM or another VPN. A device that routes
  nothing now changes nothing. A subnet router turns forwarding on for the
  mesh adapter and the adapters toward its subnets only, and turns back off
  exactly what it turned on. Its NAT is no longer replaced at every poll,
  which dropped connections.
- **The Topology map drew devices, names and links on top of each other**
  (#38). It is now two columns, coordinators and their devices, with direct
  links as arcs at the side, so a direct link no longer runs through the
  devices between its two ends.
- **The Topology map showed some things wrongly** (#38): a device that is not
  connected was drawn green; a direct link reported by both of its devices
  could change colour between refreshes, and was listed twice on a mesh with
  two coordinators; devices connected to another coordinator were not placed
  under it.
- **In `mesh tui`, pressing `n` twice on the Enroll tab lost the invite** that
  was being created (#29).
- **After a rollback the admin page kept running the newer version's page**
  (#29). It now reloads once the coordinator is back.
- **`mesh tui`'s Peers and Transfers tabs were wider than 80 columns**, and
  Send file needed a second Enter (#29). Both tables fit now, and Enter sends
  once both fields are filled.
- **A coordinator address with a link-local IPv6 zone**
  (`http://[fe80::1%25eth0]:8080`) lost the zone in the Join form (#29).
- **`0.0.0.0` and a zero-padded port were accepted** as a coordinator's
  WireGuard endpoint (#26).

### Added
- **Push to mesh tries one device of each kind first** (#19). Each
  coordinator offers a pushed build to a single one of its devices per kind
  (Linux desktop, Linux without a screen, Windows, macOS, and so on) and to
  the rest only once one of that kind runs the new version. A build that
  breaks devices then costs one device per kind, not the mesh.
  - A first device that is not heard from for three minutes after the offer,
    or that reports that the build does not run or that it went back, holds
    that kind. One that just stays on its old version for five minutes is
    replaced by the next, three at most.
  - The Updates page shows each kind's state for the coordinator you are on,
    with **Release anyway** on a held kind. A held kind also opens when one of
    the devices that was tried reports the new version after all.
  - Agents now say when self-update is off (Docker) and which update they
    refused, so a coordinator does not wait for a device that will never
    update. A healthy push takes about a minute longer per kind.
- **The internal token that coordinators share can be rotated from Settings**
  (#20). Every coordinator gets a new one without a restart and without
  editing files; devices are not affected.
  - During a rotation every coordinator accepts both tokens, then all switch
    together. The old one stays valid for one more hour, so a coordinator that
    was briefly off catches up by itself, and is then removed everywhere.
  - A rotation refuses to start, naming the coordinator that is the reason,
    when one is offline, refuses the token, cannot save a new one or runs an
    older version. A coordinator that stays off for more than the hour has to
    be joined again with a coordinator invite.
  - Coordinator invites made before a rotation keep working until they expire.
- **A coordinator with another internal token is named as such** (#20), on
  the Cluster page, on the Overview and in the log. Until now the logs said
  "401 Unauthorized" and the Cluster page advised evicting the coordinator,
  which splits the mesh. A joined coordinator whose join target refuses its
  token also starts from its own database now (#16) instead of restarting for
  good.
- **The Overview says what is wrong and what to do** (#36), in place of the
  green light and "WireGuard healthy": the WireGuard port is not reachable
  (port forwarding), one device's network blocks it, IP forwarding is off,
  another coordinator stopped answering, or nothing has reached this server
  at all (its address may have changed).
- **The first-run page offers this server's own addresses** to click, and
  explains a private or carrier-shared address before the network is created
  (#57).
- **`tools/publish-release.sh` uploads the Windows `setup.exe`** and, before
  it points devices at a release, downloads every package again and compares
  it with the manifest (#58). It keeps the manifest it replaces, and
  `ARCHITECTURE.md` section 10 now says what to do when a release is bad.
- **The Windows warning about a third-party firewall or antivirus is more
  accurate** (#28): a product that is installed but switched off no longer
  triggers it, and a check that a slow start ran out of time for is tried
  again a minute later.
- **`tools/release.sh` does a whole release in one command** (#58): it
  checks the version, the git tree, the package READMEs and the unit tests,
  builds, writes the manifest and verifies every package against it. Without
  `--publish` it stops there and lists what it would upload. An address with
  a folder publishes into that folder, for tester builds. A CI file runs
  the unit tests on every push once a GitLab runner exists.
- **Windows installs get `mesh.exe`** (#28), for `mesh tui` and the file
  commands in a terminal. Self-update does not replace it, as on Linux.

### Changed
- **The Windows app's window shows the Mokatai Mesh logo** in its title bar
  and in Alt-Tab; it showed Windows' default icon.
- **Settings is a gear and the app's Dashboard a house** (#35); they were a
  sun and a clock.
- Corrected in the docs and package texts (#30): where "Leave mesh" is, the
  `mesh add-peer` argument order, the update manifest setting, the package
  list and the code size.

### Upgrade notes
- **Delete records are kept for 90 days.** Give a coordinator that was off
  for longer a fresh join. While a coordinator on an older version is in the
  mesh it can still bring a deleted row back when it becomes leader: update
  every coordinator.
- **In a mesh of three or more coordinators, losing most of them at once
  stops changes** until an admin evicts the dead ones on the Cluster page.
  Devices stay connected meanwhile. Two-coordinator meshes are unchanged.
- **After a leave, restarting a service or container no longer rejoins with
  the invite it was installed with**, also when that invite is reusable. Join
  from the app or `mesh tui`, or give it a new invite.
- **A Windows subnet router updated from an earlier version** keeps
  forwarding on for every adapter until it is restarted or the setting is
  changed by hand: the earlier version turned it on everywhere and kept no
  note of what it changed.
- **Stopping the coordinator service no longer removes the `mokatai_mesh`
  nftables table.** The uninstaller does.

### The first v0.22.6 build

What the first tester build of v0.22.6 already had.


### Fixed
- **Installing a coordinator could take over another WireGuard VPN** called
  `wg0`, and uninstalling could delete it (#11). Mokatai Mesh now creates its
  own interface, `mesh0`, and touches no other.
- **Accepted files could not be found on Windows or saved on Linux.** The
  desktop app now opens a "Save as" window, starting in Downloads, checks that
  the file arrived intact and says where it is. Cancelling leaves the transfer
  waiting. On a Mac the file goes straight to Downloads.
- **Uninstalling on Windows left the install folder behind** after a
  self-update. The uninstaller now removes the previous version too.
- **An update that cannot run on a device is refused before the swap** (#19),
  so the device keeps its working version. The Linux programs without a window
  no longer depend on the system's C library.
- **Two devices could stay on the coordinator's path although a direct one
  worked.** A direct connection made within the same second as the attempt
  was taken for an old one and dropped.
- **A direct connection kept breaking after one of its two devices restarted**,
  as after every update. The other device went back to the old port at each
  poll. It now follows the new one.
- **Changing a device's key could cut the device off.** The coordinator dropped
  the old key before its answer reached the device through the tunnel. The old
  key now stays until the device has connected with the new one.
- **The coordinator never started on a minimal server** without desktop
  folders, while the installer said "Installed".
- **`.mesh` names stopped updating** after another program replaced
  `/etc/hosts`. The agent now recovers by itself.
- **A first deny rule closed the whole mesh.** Only a first allow rule does,
  and the page asks first.
- **Copy buttons did nothing** on an admin page opened over plain HTTP.
- **The invite page led nowhere on Windows and phones.** It now has the steps
  for each system.

### Added
- **The app says more while it cannot connect:** whether the coordinator
  answers, and what to check. A device that an admin removed says so.
- **A switch for `.mesh` names** in the app's Settings. Off removes our block
  from the hosts file.
- **The installer checks its work.** It picks free ports, and says "Installed"
  only once the coordinator answers. If not, it shows the log.
- **A backup and restore guide** in the quickstart.

### Changed
- **Windows has one installer.** `setup.exe` is the only way to install. The
  agent zip is what Windows agents download to update themselves, and no longer
  carries `install.bat`, `install.ps1`, `uninstall.bat` or `uninstall.ps1`.
- **The agent zip carries a standalone `uninstall.exe`** for devices installed
  from the old `install.bat`, which left no uninstaller and no entry under
  "Add or remove programs". It removes the install wherever it is, and asks
  before deleting the enrollment. Running the current `setup.exe` over such an
  install also works: it keeps the enrollment and adds both.

### Upgrade notes
- **Existing installs keep the name `wg0`**, so firewall rules that use it
  still work. New installs use `mesh0`.
- **Use the uninstaller from this version.** `uninstall.sh` from an older
  package deletes `wg0`, whoever it belongs to.

## v0.22.5

### Fixed
- **"Restart to update" kept bringing the old desktop app back on Linux** when
  a device updated from v0.22.0, v0.22.1 or v0.22.2 with the app open. The old
  app restarts its own renamed file, `mokatai-mesh-client.prev`, so it showed
  the old screens, asked again, and lost its icon and name. v0.22.3 fixed the
  button, but only in the new app, which such a device never reached that way.
  The updated agent now points that file at the new app, so the old button
  opens it, and an app started under the `.prev` name starts itself again
  under its own.

## v0.22.4

A security release. A device now proves with its private key that a request is
its own, so one device on the mesh can no longer act as another. The installer
turns on IP forwarding, and the coordinator is listed with the other devices.

### Security
- **A device can no longer act as another.** Devices named themselves to the
  coordinator by their public key, which every device on the mesh knows. An
  enrolled device could read another's configuration, send and read its file
  transfers, or replace its key and take its place. Requests now carry a proof
  made with the device's private key, or have to arrive through the device's
  own tunnel. Key changes and file transfers accept nothing less from any
  device. `/config` and `/report` still accept a device before v0.22.4 on a
  mesh that existed before this version, until an admin turns on **Access →
  Device proof**. New meshes start with it on.

### Fixed
- **Devices could be Online but not reach each other through a new
  coordinator** (#33): the service's sandbox kept the coordinator from turning
  on IP forwarding. The installer and the service file now do. The Overview
  page says so when forwarding is off.

### Changed
- **The coordinator is listed with the other devices** in the desktop app (the
  Dashboard and Mesh tabs), on the admin UI's Overview, in `mesh list` and on
  the Peers screen of `mesh tui`.

### Upgrade notes
- **Upgrade every coordinator first, then the devices** ("Push to mesh"). Once
  every device runs v0.22.4, turn on **Access → Device proof**.
- **A device before v0.22.4 sends and receives files, and changes its key,
  only through its tunnel.** Until it is updated, a transfer fails when the
  device reaches the coordinator only at its public address.
- **Coordinators updated from the Updates page keep their old service file.**
  If the Overview then says that IP forwarding is off, run the installer once
  on that server, or run the command it shows.

## v0.22.3

`mesh tui` now works on its own on agent and coordinator hosts: it tells the
two apart by their replies, joins a mesh from a pasted invite link, creates
invites on a coordinator, lists the cluster's coordinators and renames devices
and coordinators. Every coordinator can have a mesh IP of its own: a
coordinator that joins gets one, and coordinators that already run keep their
address until an admin gives them their own. Devices can rename themselves,
admins can name coordinators, and names drive `.mesh`. A device can be given
the new address of a coordinator that moved. Agents keep their WireGuard
session with the coordinator across polls, get failover fixes, and gain the
groundwork for changing the mesh subnet in a later release. Agents also
recognise a send-only tunnel, and Windows agents name a third-party firewall
or antivirus that can block the mesh. A coordinator now refuses, or asks
first, where a Settings save, restart, rollback or update would cut devices
off or keep it from starting again; Clear expiry no longer cuts a device off;
neither Push to mesh nor self-update installs an older version any more; and
on Linux the client's "Restart to update" starts the new client. Wire changes
are additive: new routes and optional fields that older peers ignore. Upgrade
every coordinator first, then give the agents their fixes through
self-update ("Push to mesh"), and only then give coordinators their own mesh
IPs from the Cluster page (see Upgrade notes). Agent-only hosts get the new
`mesh` only by re-running the installer: self-update replaces the agent (and,
on Linux and Windows, the desktop client), not `mesh`.

### Added
- **Every coordinator can have its own mesh IP.** Every coordinator used to
  sit on `10.77.0.1`, so a service on a coordinator box was reachable at that
  address only by the peers connected to that box. The first coordinator keeps
  `10.77.0.1`; the cluster leader gives every other coordinator a free address
  from the top of the subnet (`10.77.0.254`, `.253`, ...), and the coordinator
  saves it as `MOKATAI_MESH_COORDINATOR_IP` in
  `/etc/mokatai-mesh/coordinator.env`. A coordinator joining a mesh asks for
  its address through its join URL before it first starts in it. One that ran
  in the mesh before keeps its address, and logs why once, until an admin
  gives coordinators their own IPs (next item). From then on a running
  coordinator checks every 10 s whether another live coordinator or a peer
  also holds its address; if so it asks the leader (at most once a minute),
  saves the new address together with the one it leaves
  (`MOKATAI_MESH_COORDINATOR_PREV_IPS`) and restarts once. A coordinator that
  starts with its join URL and whose `coordinator.env` lost
  `MOKATAI_MESH_COORDINATOR_IP` (a hand edit, an old backup) asks the leader
  through that URL for the address it is registered on and saves it again;
  before an admin has given coordinators their own IPs it takes no other
  address, and starts on `10.77.0.1` when the leader gives another or does
  not answer. One without a join URL (the network's creator, or one whose
  `MOKATAI_MESH_JOIN_URL` line was removed) asks nothing and starts on
  `10.77.0.1`; if it is registered on another address, put the key back by
  hand. When several
  coordinators claim one address, the one that keeps it is the one still heard
  from, then a registered one, then the network's creator (role `primary`),
  then a role-less one before a replica, then the one known longest, then the
  lowest node id. The leader keeps no record of its answers: an answer is a
  pure function of the coordinators table (`cmd/coordinator/coordip.go`), so a
  leader change loses nothing. The peer allocator skips every address a
  coordinator row holds. A single-coordinator mesh is unchanged.
- **An admin gives coordinators their own mesh IPs.** While coordinators share
  an address, the Cluster page's warning card offers **Give coordinators their
  own IPs** to an admin; an operator or a viewer reads the same advice and that
  only an admin can do it. Its dialog shows what will happen: the coordinators
  that move and restart once, with their new address; the devices that run an
  agent older than v0.22.3 or report no version, with the coordinator each one
  is connected to, to update first; and the devices set up from a WireGuard
  config, which a move does not touch. A device's version there is the one it
  last reported to the coordinator it is connected to, which passes it on as
  `agent_version` on the device's edge in `GET /admin/topology`. **Move now**
  sets the replicated network setting `coordinator_ips` to `own`, and each
  coordinator acts on it at its next 10 s check. The leader's liveness
  heartbeat names the setting every 15 s, so a coordinator that missed it or
  was down learns it from there. The same through the API:
  `GET /admin/cluster/own-ips` returns that preview (viewer role: `enabled`,
  `coordinators` with `node_id`, `name`, `from_ip` and `to_ip`, and
  `older_devices` and `stock_devices` with `id`, `name`, `mesh_ip`, `os`,
  `version` and `home_coord_id`), and
  `POST /admin/cluster/own-ips {"confirm": true}` sets the setting (admin
  role, audited as `cluster.own_ips`; without `confirm` the answer is 409 with
  the preview). Both run on the leader, which decides who moves; a follower
  forwards them. Sending it again changes nothing.
- **Coordinators are linked over WireGuard and relay their peers to each
  other.** Each coordinator keeps a WireGuard link to every other coordinator
  that has an address of its own, carrying that coordinator's /32
  (`cmd/coordinator/coordlinks.go`, reconciled every 10 s), and relays its own
  peers across it: the nftables chain `coord_relay` masquerades the relayed
  traffic, and the forward chain always accepts traffic to the other
  coordinators. A peer connected to one coordinator therefore reaches every
  coordinator's mesh IP. A cluster whose coordinators all still share
  `10.77.0.1` links nothing.
- **A coordinator's API keeps answering on its former address.** For packets
  that arrive on `wg0`, the nftables chain `coord_former_api` redirects the API
  port of every address in `MOKATAI_MESH_COORDINATOR_PREV_IPS` (except the
  current one and any address a peer holds) to the coordinator itself. Its own
  agents keep polling and probing through the move and learn the new address
  at their next poll. Only the API port is redirected.
- **Admin UI: mesh IPs and the shared-address warning.** The Cluster page shows
  each coordinator's mesh IP before its WireGuard endpoint, the Peers table's
  Mesh IP column shows a coordinator's own address (it showed the WireGuard
  endpoint), and the coordinator detail has a Mesh IP row. A shared address
  gets a `duplicate IP` or `IP used by a peer` badge, and the Cluster page
  shows a warning card that says what to do; when every coordinator on the
  page has its own address it says "Every live coordinator has its own mesh
  IP." `GET /admin/cluster` rows carry `ip_conflict` (`coordinator` or `peer`);
  a row silent for more than 5 minutes is neither counted nor flagged.
- **Devices rename themselves; admins name coordinators.** A device renames
  itself from the client's Settings card, from `mesh tui` (`n` on the agent's
  Status tab) or through the agent's loopback `POST /rename {"name": "..."}`.
  The agent sends the request through the tunnel to its coordinator's mesh
  address (`POST /rename`), and the coordinator accepts it only from the
  device's own overlay address, at most 6 attempts a minute per device. An
  admin still renames any device (`PATCH /admin/peers/{id}`; the admin UI's
  peer detail now opens with a Name section and a Rename button), and names a
  coordinator from the Cluster page, from the coordinator's `mesh tui`
  Status tab (↑/↓ selects, `n` renames) or with
  `PATCH /admin/cluster/{node_id} {"name": "..."}` (admin role; `""` clears
  the name and the node id is shown again). Coordinator names are stored in
  `coordinators.name` and `coordinators.name_updated_at`. The leader stamps
  each rename, and the name reaches every coordinator through the leader's
  15 s membership updates and the renamed coordinator's own heartbeat; the
  newer stamp wins. Renames are audited as `peer.rename` and `coord.rename`,
  with the old and the new name.
- **Names drive `.mesh`.** `/config` carries `self_name` and each
  coordinator's `name` and `name_updated_at` (the leader's stamp of its last
  rename), and the `/enroll` reply `self_name`; the agent keeps its own name
  in its state file (`self_name`). The agent's hosts block now also lists this
  device's own name and every named coordinator's `<name>.mesh`; a
  coordinator's node-id name keeps working as an alias. Coordinators claim
  names first: when a device's name equals a coordinator's name or node id,
  the coordinator keeps the plain name and the device becomes
  `<name>-<last octet>.mesh` (before, both were suffixed). A device whose own
  name is contested shows the suffixed name that the rest of the mesh resolves
  for it. Agent `/status` gains `name` and `mesh_name`, and `name` on
  `current_coord` and `known_coords`; the client's Settings and Mesh pages and
  `mesh tui` show them.
- **A device can be given the address of a coordinator that moved.** A device
  learns a coordinator's new public IP, WireGuard port or API port only from a
  poll that reaches that coordinator, so one that reaches it only through its
  tunnel stayed cut off until it was enrolled again. Now the user gives it the
  new address: the client's Settings page (Coordinator connection, Change…),
  `mesh tui` (`c` on the agent's Status tab) or the agent's loopback
  `POST /coordinator` with `wg_endpoint` (an IPv4 address and port, such as
  `203.0.113.7:51900`), `api_url` (an `http://` or `https://` URL with a host,
  such as `http://10.77.0.1:8443`) or both; `node_id` names another
  coordinator than the current one (the client's form and `c` name the one
  whose addresses they show, which a poll can replace as the current one
  while the form is open). A new public IP or WireGuard port needs only the
  endpoint. After a new API port, a device that reaches the coordinator only
  through its tunnel keeps the coordinator's mesh IP in the API URL, as the
  form shows it, and changes only the port; a public address there only helps
  a device that reaches the API from outside. The device dials the endpoint
  at once and keeps it first in that coordinator's list across polls and
  restarts (`wg_endpoint_override` in its state file and in `/status`), while
  the coordinator may still advertise the old one; it polls the API URL first
  (one given for a coordinator other than the current one, only until a poll
  succeeds).
  With the connection off, the address waits until it is turned on; on iOS it
  can be set only while the tunnel is on. The route answers 200 with the
  coordinator, 400 for a refused address, 404 for an unknown `node_id` and
  409 when the device is not enrolled. If the endpoint set stops working
  while another endpoint of that coordinator works, the device moves to that
  one but re-tests the set one every five minutes, without a tunnel for up to
  about 20 s each time: set the working address on the device. The client's
  form and `c` show the endpoint in use, and saving it unchanged replaces the
  set one.
- **`mesh tui` on a coordinator: invites and the cluster list.** `n` on the
  Enroll tab creates a single-use peer invite valid for 24 hours and shows its
  link, its code and the one-liner for a Linux device with nothing installed
  (`curl -fsSL <link>/install.sh | sudo bash`); against a coordinator older
  than v0.20.0 it creates a legacy peer with an enrollment URL and token
  instead. The Status tab lists every coordinator of the cluster, stale ones
  included, with its name (or node id), its mesh IP and the flags `leader`,
  `this node`, `duplicate IP` or `IP used by a peer`, and `stale`. When a
  v0.22.3 coordinator reports that a coordinator has no mesh IP of its own, the
  tab shows a warning and, when the terminal has room, points to the admin
  UI's Give coordinators their own IPs.
  The list scrolls with the cursor when it does not fit.
- **Agent groundwork for changing the mesh subnet in a later release.** No
  coordinator up to v0.22.3 changes a device's address, and each serves the
  network of its own `--network-cidr`. So while every coordinator runs with
  the same `--network-cidr` (every installer-made mesh), no agent changes
  its plan in this release: a repeated plan writes the same state file and, on
  a `/24` network, runs the same interface commands
  (`TestRepeatedPlanChangesNothing`). Coordinators started by hand with
  different `--network-cidr` values each offer their own network, and an
  agent that hears from both takes each offer that passes the checks below
  and restarts for it, at most once every 10 minutes; no test covers
  coordinators that disagree, so give every coordinator the same value (see
  Upgrade notes). A hand-set network of another size now gives the interface
  its prefix length (see Changed). When a later
  coordinator offers a new `assigned_ip` / `network_cidr` in `/config`, the
  agent checks it (an ordinary address inside the network, prefix length 8 to
  30, no coordinator endpoint inside the network, no overlap with a local
  network unless the coordinator sets `network_overlap_ok`, at most one change
  every 10 minutes), saves it with a way back (`prev_plan`) and restarts onto
  it: re-exec in place on Linux, macOS and Docker, a service restart on Windows
  (new exit reason `ExitReaddress = 5`), new network settings pushed in place
  on iOS. It goes back to the previous address when the OS refuses the new one
  at start, or when no coordinator has answered on it for 10 minutes of
  polling. An answer from a coordinator that is behind (a lower `network_gen`)
  is passed over. The new state-file keys `network_gen`, `last_readdress` and
  `prev_plan` are omitted while empty (`internal/agentcore/readdress.go`).
- **The agent recognises a send-only tunnel (#7).** When its probes of the
  coordinator have gone out through the tunnel unanswered for 3 minutes while
  the WireGuard handshake stays fresh, traffic leaves the device and nothing
  comes back: a firewall or antivirus on the device drops what the tunnel
  delivers (a Windows peer behind Norton, July 2026), or the coordinator
  drops the device's traffic.
  The agent logs `probe: tunnel appears send-only: ...` once with the likely
  cause, and `probe: tunnel no longer send-only: ...` once when it ends; in
  between it logs only the first `probe: rotating coord endpoint` line, and
  the closing line counts the rest. The client shows a **Send-only** state
  with one sentence instead of Connected or Disconnected; when the replies are
  dropped on a Windows PC, the sentence points at a third-party firewall or
  antivirus. `mesh tui`'s agent Status tab gets a Tunnel row. Agent
  `/status` gains `tunnel_state` (`send_only`), `send_only_since` and
  `send_only_reason`: `local_drop` (the replies reach the device and are
  dropped there) or `no_reply` (nothing comes back).
- **The Windows agent names a third-party firewall or antivirus (#6).** Such
  a product filters the tunnel on its own: the agent's allow rule in Windows
  Firewall does not reach it, and turning Windows Firewall off proves
  nothing. The agent asks Windows Security Center at start and again when the
  tunnel turns send-only (two read-only PowerShell queries, at most 10 s,
  which the tunnel never waits for) and logs each product once, for example
  `Norton 360 is managing this device's firewall; if peers cannot reach this device, trust the mesh network (the agent's interface wg0) in Norton 360`.
  Windows' own Defender and Firewall do not count. The client shows a warning
  card on its Dashboard and Settings pages, and names the product in that
  Send-only sentence. Agent `/status` gains `third_party_firewall` and
  `third_party_antivirus`. Windows Server has no Security Center: the agent
  logs that once and finds nothing.
- **Troubleshooting a Windows peer that is online but unreachable (#8).**
  `ARCHITECTURE.md` (Failure modes + debugging) walks through it: who owns the
  firewall, the tunnel state in `/status`, telling it apart from a key
  mismatch, and the fix (trust the mesh network in the suite; allowing the
  agent's program is not enough).

### Changed
- **The agent asks the other coordinators only at their underlay URLs.** When
  every URL of its current coordinator fails, the poll tries the other
  coordinators at their public or LAN API URLs, no longer at their mesh
  addresses. With distinct addresses those are answered through the agent's
  own hub (its relay while the hub's API restarts, or its former-address
  redirect), and such an answer used to move the hub to a coordinator the
  agent might not reach. The current hub is still polled at its own mesh URL
  first. An agent that reaches the coordinators' APIs only through the tunnel
  therefore keeps its hub while that hub's API is down, and logs
  `poll: no reachable coordinator`.
- **A coordinator refuses `/config` and `/report` relayed by another
  coordinator** with `421 Misdirected Request` ("request came through another
  coordinator's relay; ask this coordinator directly"). Such a request carries
  the mesh IP of a coordinator this one links to, which the relay's masquerade
  gives it. Agents up to v0.22.2 that ask another coordinator at its mesh URL
  while their own coordinator restarts are therefore no longer moved to that
  coordinator through the relay; every agent takes the 421 as a passing error
  and tries its next URL. Other routes, file transfers and the former-address
  redirect are unchanged, and a cluster without coordinator links is
  unaffected.
- **Names are compared by their `.mesh` name.** "My Laptop" and "my-laptop"
  collide. A rename is refused with 409 when another device, a coordinator (by
  name or node id) or a pending single-use invite already uses the name, and
  with 400 when the name is an IP address or has no letter or digit. A device
  may not give itself a bare number or a name starting with `coord-` or
  `conflict-`, and its 409 does not say who owns the name. A coordinator
  removed after 5 minutes of silence keeps its two names reserved against
  self-rename for 7 days. Existing names stay valid until someone changes
  them. `PATCH /admin/peers/{id}` with a taken name answers 409 with a sentence
  that names the owner (it was a raw 500), and an unknown id answers 404 (was
  500). `POST /admin/peers` and named peer invites answer 409 when a
  coordinator answers to the name.
- **Audit.** An evict is now recorded as `coord.evict` (it was recorded under
  its raw path). A self-rename's actor is `peer:<id>` with kind `peer`, and a
  refused request names its target.
- **The admin Cluster page** titles each coordinator by its name, or by its
  node id while it has none, marks the coordinator that served the page
  `this coordinator`, and says `leader` and `follower` for the elected leader
  and the others (it said `leader` for the primary-role row). The Peers table,
  the coordinator detail (which now lists the node id), the topology view and
  the Audit page use coordinator names too.
- **`coordinator.env` is replaced whole.** The coordinator writes it to a
  temporary file next to it, syncs it and renames it over the old one, keeping
  its mode and owner, and following a symlink to its target. This covers the
  setup wizard, the Settings page, admin-token rotation and the overlay-IP
  save. A failed write leaves the file as it was; it used to cut it short.
- **Settings asks before it changes the address devices dial.** Devices dial
  the public endpoint they last got from their coordinator and learn a new
  one only from a poll that reaches it, so a new public endpoint or WireGuard
  port cut off every device that reaches the coordinator only through its
  tunnel, and every device set up from a QR code. While enrolled, active
  devices exist, `POST /admin/settings` now answers such a change with 409
  `{"confirm_required": true, "devices": <n>, "message": "..."}`; the message
  names the number of devices, the safe ways (keep the router's external
  port and forward it to the new internal port; keep the old public address
  forwarding until every device has polled; give QR devices a new config)
  and how to reconnect a device that loses its coordinator all the same: give
  it the new address on the device (see Added).
  The change is saved only when sent again with `"confirm": true`, which the
  admin page does after asking. Change the address before devices enrol
  (`QUICKSTART.md`).
- **The interface prefix length comes from the network CIDR.** The agent uses
  the prefix length of `network_cidr` when it is an IPv4 prefix of 8 to 30
  that holds the device's address and no coordinator endpoint the agent knows,
  the LAN endpoints it remembers for a coordinator included (it dials and
  polls those too); otherwise it uses `/24`, as before. Every installer-made
  mesh is `10.77.0.0/24`, so nothing changes there. With a coordinator started
  with a hand-set `--network-cidr` other than `/24`, desktop agents route that
  whole network into the tunnel from their next start, as iOS already did (see
  Known limitations).
- **Agents never self-update to an older version.** An agent installed any
  version its coordinator advertised that differed from its own, so during a
  rolling upgrade a v0.22.2 coordinator that pushed the release its manifest
  still listed took v0.22.3 agents back to v0.22.2. An agent now installs
  only a newer version, compared as the coordinator compares them (by number,
  with or without a leading `v`, a pre-release such as `v0.23.0-rc1` before
  its release), and logs `self-update: coordinator
  advertises vX, older than the running vY; not downgrading` once per
  version. A replica
  coordinator told by Push to mesh to apply an update older than itself
  refuses it the same way, with 409; the leader's Rollout state shows that
  replica as failed, with the reason when the leader runs v0.22.3. Agents and
  coordinators built without a version (`dev`) still take any version.
- **`mesh tui` detection.** A coordinator is recognised by its own
  `/setup/status` reply and an agent by its `/status`; anything else that
  answers on the coordinator port is ignored. The coordinator is looked for at
  `MOKATAI_MESH_LISTEN` from `/etc/mokatai-mesh/coordinator.env` (port 8080
  when the key is absent). Reading that file needs root, so use
  `sudo mesh tui` on a coordinator host; `--coord` and `--token` without
  `--url` use that address too. If both run on one host the coordinator TUI
  opens, and `mesh tui --agent` opens the agent. A coordinator of v0.15.1 or
  older (only `/healthz`) is detected only when no agent answers; with one,
  use `mesh tui --coord`. The admin token is read from the env file the way
  systemd reads it: spaces around `=` allowed, one pair of surrounding quotes
  dropped, the last line wins. The start-up errors say where the TUI looked.
- **`mesh tui` forms and panels.** The Join form takes an invite link, an
  invite code, a legacy enrollment token or the coordinator address in either
  field, and finds a link inside pasted text (a chat message, the install
  one-liner). A coordinator address typed next to a link is used instead of
  the one inside it, for a device on the coordinator's own LAN. Input that
  cannot work is refused before anything is sent, and the form submits on the
  first Enter once its fields are complete. Joining with an invite code needs
  agent v0.20.0 or newer. Every form shows `Ctrl+U clear field`, and help and
  error text is wrapped at 72 columns. The panels that show an invite or an
  enrollment token close only on Enter or Esc. `mesh tui` no longer captures
  the mouse, so the terminal's own paste and selection work without Shift.
  While the key help (`?`) is shown, keys no longer reach the screen behind
  it.

### Fixed
- **`sudo mesh tui` on an agent host opened the coordinator TUI** whenever
  another program answered on port 8080 (seen with Open WebUI), and a
  coordinator on another port was never found (see Changed).
- **Pasting an invite link into `mesh tui`'s Join form enrolled nothing and
  showed no error.** The form always sent the legacy URL + token pair, and the
  refresh after the action overwrote the error. It now redeems links and
  codes, keeps a failed join on screen, and waits up to 30 s for the agent to
  come back after the join.
- **The tunnel stalled for about 5 s after polls.** Every `/config` poll
  deleted and re-created the coordinator peer. Right after a poll that had
  needed a fresh handshake (after enrolling, an agent restart or a switch to
  another coordinator), the coordinator ignored the agent's next handshake,
  and with short poll intervals this repeated on every poll. The poll now
  leaves the hub peer in place, and only changes its endpoint or allowed IPs
  when they differ from what it asks for
  (`wgagent.(*Interface).ReplacePeersKeeping`), so the coordinator peer's last
  handshake and byte counters also no longer restart every poll.
- **After failing over through its `/config` poll, an agent could move its hub
  again within seconds** to a coordinator it cannot reach (the dead one, or one
  seen only through another coordinator's relay) and stay offline for 30 to
  50 s, until the next poll round. A poll-driven switch now starts the same
  30 s switch cooldown as a probe-driven switch and drops an endpoint
  revert-test in progress, and a probe decision that was in flight during the
  switch is dropped. The defect is in v0.22.2 agents. A probe-loop failover
  whose candidate changed its mesh address while it was being dialled (a
  coordinator renumbering itself) is dropped as well; the next probe tick, 5 s
  later, chooses again.
- **On Windows a refused overlay probe read as no answer.** Windows reports a
  refused connect with Winsock's own error code, which the probe did not
  recognise, and it sends the SYN again after the reset, which can outlast the
  probe's 2 s. So a Windows agent took a direct peer with nothing listening on
  the probed port for unreachable (its direct path fell back to the hub), and
  likewise a coordinator whose API is down while its `wg0` is up; the
  send-only watch (see Added) would have reported such a coordinator as a
  send-only tunnel after 3 minutes. The probe now counts Winsock's refusal,
  and on Windows it sends the SYN again only once.
- **Two state-file saves at the same moment could fail or leave a torn
  file** (poll loop, probe loop, the pause, resume, rename and rotate-key
  handlers). Saves are now serialised.
- **A coordinator that missed a peer rename deleted another device's row**
  when the freed name was given to a different device, on a follower or in a
  new leader's election merge. The stale row is now renamed `conflict-<id>`
  and keeps its key, address, tags and disabled/expiry state; the device's
  next update or a rename gives it a real name again. Coordinators before
  v0.22.3 still delete the row.
- **A coordinator that joined a mesh let through traffic that the mesh's
  default policy denies.** A coordinator with no rules yet starts with the
  default policy `allow`, and the sync from its join URL took the rules but
  not the policy. In a mesh whose default policy is deny, set by an admin or
  by the first rule, the devices connected to a coordinator that joined it
  could therefore reach each other where no rule covered the pair, until an
  admin set the policy again or an election replaced it; an election could
  as well pass that `allow` on to every coordinator. A coordinator that
  missed a change of the policy, for example while it was down, kept its
  old policy the same way. A coordinator that joined a mesh now takes the
  default policy, and whether an admin set it, from its join URL at every
  start, before it loads its first ruleset, and every coordinator takes the
  leader's from the leader's heartbeat within 15 s, also when its join URL
  missed the change. Since v0.20.0.
- **A file sent to an IP address could reach a device named like that
  address** ("10.77.0.5"). A recipient that parses as an IP address is now
  looked up by address only. `mesh send <file> <your own name>` is refused
  with "cannot send to yourself"; before, only your own mesh IP was caught.
- **`mesh tui` at 80 columns.** The "Peer created" panels (88 and 102
  columns), the Peers table (95), the agent's tab strip (86), the Edit-peer
  form with a 64-character name and the coordinator's Status tab after a
  failed update check (159 with a failed DNS lookup) were wider than an
  80-column terminal, and the title bar wrapped; it is now cut to the terminal
  width. The agent Status tab's coordinator URL, WireGuard endpoint and error
  line, the coordinator Status tab's check error and error line, the values in
  the title bar, the cells of the coordinator's Peers table (each device
  reports its own OS, arch and flavor) and the agent's Transfers tab (the
  sending device names the file) are flattened, so an escape sequence or a
  line break in them cannot break the screen.
- **`mesh transfers` and `mesh accept` printed a file's name as the sending
  device chose it**, so an escape sequence in it could clear the terminal or
  rewrite its clipboard, and a line break could add a row to the table. They
  now print control characters as `?`.
- **Accepting a file whose name the receiving device could not save never
  finished.** Linux file systems take at most 255 bytes per name and Windows
  255 characters, and a Chinese or Japanese character is 3 bytes, so a
  100-character name from a Windows device is 300 bytes on Linux; a name of
  253 to 255 bytes accepted a second time ran over as well, as its copy is
  named `name(1)`. A Windows device also refuses `< > : " | ? *` and control
  characters, which names from Linux, macOS and iOS devices can hold. The
  receiving agent then kept a CPU core busy for good looking for a free
  name, `mesh accept` and the client's Accept never answered (`mesh tui`
  gives up after 5 s), and every try left the download in a hidden
  `.mesh-recv-…` file in the receive directory, which can be deleted. The
  sending agent, the coordinator and the receiving agent now cut a name over
  200 bytes to at most 200, keeping its extension and whole characters; a
  byte that is not part of a UTF-8 character, which a Linux name can hold,
  counts as the 3-byte `�` that devices receive in its place. A Windows
  device saves those characters as `_`, puts `_` in front of a name that
  Windows keeps for a device, such as `COM1`, or `aux.c` and `con.h` on
  Windows 10, which it could not save either, and turns a `\` in a name
  from Linux or macOS into `_` instead of dropping what comes before it; a
  NUL, which no file system takes, becomes `_` everywhere. As the coordinator lists the cut name, a device still on
  v0.22.2, or the iOS app until its next build, gets it once its
  coordinator runs v0.22.3, whichever device sent the file; a Windows
  device on v0.22.2 still hangs on those characters until it is updated.
  An accept that still finds no name to save under (the file system refuses
  the name, or the name and `name(1)` to `name(1000)` are all taken) fails
  with an error, removes the download and leaves the transfer pending.
  Since v0.20.0.
- **The agent's "tunnel up" log line** showed an empty coordinator right after
  enrolling (`(coord )`). It now names the coordinator by its name or node id,
  and leaves the parenthesis out when it knows neither.
- **The Settings page and the setup wizard saved a public endpoint that agents
  cannot dial**: a DNS name, an address without a port, or port 0. Devices
  enrolled after that could not start their tunnel, running agents stopped
  applying the coordinator's answers, and an agent that switched to such an
  endpoint after an outage could not start again. Settings and both wizard
  routes now refuse it with 400 before anything is written (see Known
  limitations).
- **Clear expiry cut the device off.** The admin page sent `expires_at` 0,
  which the coordinator stored as an expiry in 1970: the device lost its
  tunnel at once, the reaper disabled it within a minute, and Enable alone was
  undone at the next reaper tick. 0 or less now means no expiry, as `null`
  does, and the page sends `null`. Correcting an expiry that had just passed
  also left the device cut off on the coordinator that took the change; any
  change to the expiry now puts the device's key back there once the device is
  active again. Both since v0.20.0.
- **A Settings save, admin-token rotation, Restart, Rollback or an update
  could take down a coordinator that joined a mesh for good.** Such a
  coordinator syncs from its join URL (`MOKATAI_MESH_JOIN_URL`) at every
  start and exits when the URL does not answer, so it could not come back.
  While the join URL does not answer, these requests and the leader's update
  push to that coordinator are now refused with 409 before anything is
  written, and the answer says which line to fix (see Known limitations).
  A push of the version the coordinator already runs is not refused: it
  restarts nothing (see Push to mesh below).
  The check reads that line as the next start will, so once it is fixed or
  removed the requests go ahead.
- **A Settings save with a WireGuard port that another program holds took the
  coordinator down**: it exited to restart and could not start again, since
  `wg0` cannot listen on a taken port, and systemd kept retrying. Such a port
  is now refused with 409, also when confirmed (see Changed). The log line of
  a saved change lists the values again; it printed `map[]`.
- **Push to mesh could downgrade the mesh.** It pushed the manifest's latest
  version whatever that was, and agents and replica coordinators installed
  any version they were pushed; a coordinator installed from a local tarball
  before its version was published therefore pushed the older one to every
  device and coordinator. A manifest whose latest version is older than the
  coordinator's own is now refused, and agents and replicas refuse an older
  version themselves (see Changed).
- **Push to mesh offered the update only to the devices connected to the
  leader.** A device is offered an update only by the coordinator it is
  connected to, and only the leader, which runs the push, offered it, so the
  devices of every other coordinator kept their version, among them the
  older devices that the upgrade order updates before coordinators move. The
  leader's liveness heartbeat (every 15 s) now names its push, and every
  coordinator on v0.22.3 offers it to its own devices from the next
  heartbeat on, with the archives its own manifest lists, which must name
  the same latest version. Cancel push ends it the same way, and a new
  leader keeps it. Each coordinator counts only its own adverts: the
  leader's Updates card shows those sent to the devices connected to it.
- **Push to mesh reinstalled and restarted coordinators that already ran
  the pushed version.** Besides the devices, Push to mesh asks every other
  coordinator to update itself from its own manifest. One that already ran
  the manifest's latest version downloaded it again, reinstalled it and
  restarted, and the devices connected to it lost it for a moment. It now
  answers `already on v0.22.3` and installs nothing, so step 2 of the
  upgrade order (see Upgrade notes), where every coordinator already runs
  v0.22.3, restarts none of them; the leader's Updates card shows such a
  coordinator as triggered, then as converged at its next heartbeat. Since
  v0.17.2.
- **On Linux the client's "Restart to update" pill came back after every
  restart.** The agent updates the desktop client by renaming the running
  `mokatai-mesh-client` to `mokatai-mesh-client.prev` and putting the new one
  in its place, and Linux reports a running program's path under its new
  name, so the client restarted the old binary. The client now restarts from
  the path it was started from, which holds the new client, and a client that
  was itself started from `mokatai-mesh-client.prev` restarts into
  `mokatai-mesh-client`. macOS and Windows report the path a program was
  started from either way and are unchanged.

### Upgrade notes
- **Upgrade every coordinator, push the devices, then give coordinators their
  own IPs.** In this order:
  1. Install v0.22.3 on each coordinator (Settings → Updates → Install update
     on that coordinator, or its installer). No address changes: coordinators
     that share `10.77.0.1` keep it, each logs why once, and the Cluster page
     flags them `duplicate IP`. A coordinator that joins after the upgrade
     gets an address of its own at once, when the cluster has a leader as it
     starts; one that starts while there is none, for example right after the
     leader restarted, stays on `10.77.0.1` until step 3.
  2. Push v0.22.3 to the devices ("Push to mesh"). Every coordinator offers
     it to the devices connected to it, which update at their next poll; the
     dialog of step 3 lists the devices that have not. The push does not
     reach an iOS device, which needs the new app build, or a Docker agent,
     which runs with `--no-self-update` and needs the v0.22.3 image.
  3. On the Cluster page, click **Give coordinators their own IPs**. The
     dialog lists the coordinators that move and the devices that still run
     an older agent; update those first. Then click **Move now**. Each
     coordinator that moves restarts once, within about a minute, the leader
     too if it has to move. Several may restart in the same 10 s window, so
     the cluster can be without a leader for 5-10 s once.

  Why this order: while a coordinator restarts onto its new address, a device
  on v0.22.2 or older that reaches that coordinator's API only through its
  tunnel can be moved to the first coordinator through the address the
  restarting one left, and loses its connection if it cannot reach the first
  coordinator. A v0.22.3 device stays with its coordinator. Devices set up
  from a WireGuard config are not affected. A coordinator still on an older
  version stays on `10.77.0.1` and is not reachable from the peers of other
  coordinators until it is upgraded. Name coordinators and let devices rename
  themselves once every coordinator has its own address. Restarting a
  coordinator also drops its reserved names of removed coordinators and its
  rename counters.
- **Once coordinators have their own IPs, `10.77.0.1` means the first
  coordinator.** Anything on the box of a coordinator that moved that was
  bound to or reached at `10.77.0.1` must use the address shown on the
  Cluster page (or on the coordinator's `mesh tui` Status tab). Agents need
  no action: the API port keeps answering on the former address for the
  peers connected to that coordinator, so their polling and probing carry on
  and they learn the new address at their next poll. For those peers the API
  port on the former address therefore still reaches their own coordinator,
  not the first one. The same holds for the first coordinator's `.mesh`
  names on that port. To open a particular coordinator's admin UI from such
  a device, use that coordinator's public or LAN URL; the Cluster page marks
  the coordinator that served it `this coordinator`.
- **On a coordinator box, another coordinator's mesh IP stands for that
  coordinator and every device connected to it.** A device reaches the other
  coordinators through the relay of the coordinator it is connected to,
  which replaces the device's address with that coordinator's mesh IP, and
  ACL rules never apply to traffic towards a coordinator's mesh IP. A
  firewall rule or service allow-list entry that admits another
  coordinator's mesh IP therefore admits every device connected to that
  coordinator, ACL-restricted ones included, and one that admits a device's
  own address matches only while the device is connected to this
  coordinator. On a coordinator that moved, an entry that still admits
  `10.77.0.1` now admits the first coordinator and its devices. Protect
  services on coordinator boxes with their own authentication.
- **Do not roll back a coordinator whose mesh IP is not `10.77.0.1`.**
  Versions before v0.22.3 ignore `MOKATAI_MESH_COORDINATOR_IP`, so such a
  coordinator, once rolled back (Settings → Updates → Rollback, the `.prev`
  binary or an older installer), starts on `10.77.0.1` beside the coordinator
  that holds it (the other coordinators' Cluster pages show `duplicate IP`),
  and nothing answers at its own address any more. Its devices that poll it
  there and reach its API only through the tunnel stop getting `/config`. The
  failover probe of any of its devices then dials the coordinator on
  `10.77.0.1` through the device's own tunnel, where the rolled-back
  coordinator answers, and can move the device to that other coordinator; a
  device that cannot reach the other coordinator's WireGuard endpoint loses
  its tunnel and stays cut off, also after the rollback is undone. Keep the
  coordinator on v0.22.3 instead; installing v0.22.3 again brings it back on
  its saved address. If you must roll back, first pin the address with a
  systemd drop-in whose `ExecStart` adds `--coordinator-ip <its mesh IP>`, and
  remove the drop-in once the coordinator runs v0.22.3 again. Until the
  coordinator runs with that flag, Rollback on it, and Install from file with
  a version before v0.22.3, answer 409 and say so; the `.prev` binary and an
  installer run by hand are not stopped.
- **New coordinator settings.** `MOKATAI_MESH_COORDINATOR_IP` is the
  environment default of `--coordinator-ip`; passing the flag on the command
  line pins the address, and that coordinator never moves.
  `MOKATAI_MESH_COORDINATOR_PREV_IPS` / `--coordinator-prev-ips` is a
  comma-separated list of former addresses whose API port keeps answering
  (anything outside `<prefix>.1-254` is dropped). The shipped systemd unit
  needs no change: its `EnvironmentFile` exports both. If you move a
  coordinator by hand, list its old address there. A coordinator does not move
  itself, and logs why once as `coordinator ip: ...`, when it ran in the mesh
  before and no admin has given coordinators their own IPs yet (the
  replicated network setting `coordinator_ips`, which coordinators before
  v0.22.3 store and ignore), the address is pinned by the flag,
  `coordinator.env` is missing or not writable, it is not run by systemd
  (unless `MOKATAI_MESH_ENV_FILE` is set), the leader is older or does not
  answer, or one of the two keys is set on two lines of `coordinator.env`.
  Remove the extra line and it moves within a minute.
- **The coordinator must be able to write the directory of
  `coordinator.env`**, because the file is now replaced through a temporary
  file and a rename. The shipped unit allows it (`/etc/mokatai-mesh` is in
  `ReadWritePaths`); a custom unit needs the same.
- **The relay and the former-address redirect need Linux 5.2 or later**
  (nftables NAT in an `inet` table). On an older kernel, or after any failed
  load, the coordinator logs
  `acl: coordinator relay rules could not be loaded (...); peer rules applied without them`
  once, keeps running on the peer rules, tries again once a minute and logs
  `acl: coordinator relay rules loaded again` when they load.
- **Do not pin a coordinator's address inside the peer range** (`.2` upward).
  Automatic coordinator addresses come from `.254` downward and peers from
  `.2` upward; a former coordinator address that a peer now holds is never
  redirected (see Known limitations).
- **A mesh with a hand-set `--network-cidr` other than `/24`.** Every
  installer-made mesh is `10.77.0.0/24` and needs nothing. On a mesh whose
  coordinators were started by hand with another size, each desktop agent
  (Linux, Windows, macOS) gives its interface the network's prefix length
  from its first start on v0.22.3, the restart of its self-update included,
  and so routes that whole network into the tunnel, not only the `/24` around
  its own address (see Changed; iOS already did). Before you upgrade, check
  that every coordinator is started with the same `--network-cidr`:
  coordinators that disagree make an agent that hears from both restart, at
  most once every 10 minutes (see Added, agent groundwork). Also keep every
  coordinator endpoint, LAN endpoints included, outside that network: an
  agent that knows one inside it stays on `/24` (see Known limitations).
- **A device cut off by Clear expiry before this release** still holds the
  1970 expiry, which the admin page shows as Expires: Never, and the reaper
  disables it again after every Enable. After the upgrade, open the device,
  set any future expiry, click Clear expiry, then Enable.
- **Set the default policy again before you upgrade a mesh that should deny.**
  Before this release a coordinator that joined a mesh whose default policy
  is deny could run with `allow`, and an election, the upgrade's restarts
  included, could pass that on to every coordinator (see Fixed). From
  v0.22.3 every coordinator takes the leader's policy within 15 s, an
  `allow` too, and before the upgrade no page shows who holds what: the
  Access page shows the policy of the coordinator that serves it, and the
  v0.22.2 Cluster page calls the first coordinator `leader` whether it leads
  or not. So if your mesh should deny what no rule allows, open the Access
  page of any coordinator before you upgrade and click Denied, even if it
  already shows Denied: the click goes to the leader, which sends it to
  every coordinator. The deny is then one an admin set, so deleting the
  last rule no longer turns it back to allow. About a minute after the last
  coordinator restarted, check Default policy once more on any coordinator.
- **Hard-reload the admin page** after the upgrade (Ctrl+Shift+R in a browser;
  close and reopen the admin window). The admin UI has no `Cache-Control`, and
  the Cluster, Peers and rename changes are in the new page.
- **New and changed routes.** `POST /internal/coord-ip`
  (`{"node_id", "current_ip"}`, answered with `{"overlay_ip"}`; internal
  token; runs on the leader, a follower forwards it). A leader on v0.22.2 or
  older answers 404; the coordinator that asked keeps its address and asks
  again a minute later. `GET` and `POST /admin/cluster/own-ips` (see Added;
  a leader before v0.22.3 answers 405, and the Cluster page then offers no
  button).
  `POST /rename` (a device renames itself; accepted only through the device's
  own tunnel, at most 6 attempts a minute per device; a request from any
  other address is refused and audited up to 6 times a minute per source
  address, then answered 429; a request with a disabled or expired device's
  key is refused and audited every time, as on `POST /rotate-key`).
  `PATCH /admin/cluster/{node_id}` (admin role, runs on the leader; an older
  leader answers 405, or 404 before v0.20.2). The agent's loopback
  `POST /rename` answers 200 `{"name", "mesh_name"}`; 409 while the connection
  is off or the device is not enrolled; 501 when the coordinator is older than
  v0.22.3 or publishes no mesh IP; 502 when the coordinator cannot be reached
  through the tunnel; and the coordinator's own sentence for 400, 403, 409 and
  429. The agent's loopback `POST /coordinator` (see Added) answers 404 on an
  agent before v0.22.3. `/config` and `/report` relayed by another coordinator
  get 421; older agents just try their next URL. `POST /admin/settings` takes
  `confirm` and answers a new public endpoint or WireGuard port with 409 while
  devices are enrolled (see Changed); a script that changes them must send
  `"confirm": true`. Other existing routes answer differently (see Fixed):
  `POST /admin/settings`, `/setup/primary` and `/setup/join` answer 400 for a
  public endpoint agents cannot dial; `POST /admin/settings`,
  `/admin/rotate-admin-token`, `/admin/restart`, `/admin/update/apply`,
  `/admin/update/apply-local`, `/admin/update/rollback` and the replica's
  `/coord/update/apply` answer 409 while a joined coordinator's join URL does
  not answer, and the rollback, and the upload of a version before v0.22.3,
  also while the coordinator's mesh IP comes from `coordinator.env` and is
  not `<prefix>.1`;
  `POST /admin/update/push-to-peers` and `/admin/update/apply` answer 400,
  and `/coord/update/apply` 409, for a manifest whose latest version is older
  than the coordinator, and `/coord/update/apply` 200 (`already on vX`, which
  every leader takes for success) instead of 202 for one whose latest version
  it already runs; `PATCH /admin/peers/{id}` takes an `expires_at`
  of 0 or less, like `null`, as no expiry; and `GET /transfers` lists a file
  name cut to at most 200 bytes as devices decode it, and a NUL in it as
  `_`. Between coordinators, the
  heartbeat carries the sender's `name` and `name_updated_at`, the leader's
  also `push_target` and `push_default_os` while it runs a push,
  `coordinator_ips` once an admin gave coordinators their own IPs, and
  `default_policy` and `default_policy_source`, and the replicated delete of
  a coordinator carries `reaped` when the leader removed it for silence;
  older coordinators ignore them.
- **Renaming needs the leader on v0.22.3**, and self-rename also the device's
  home coordinator, with the coordinator's API reachable on its mesh address.
  Behind a reverse proxy, a firewall on the WireGuard interface or `--listen`
  bound to one outside address, only an admin can rename. Name coordinators
  once the whole cluster runs v0.22.3: a coordinator on an older build can be
  named but cannot restore its name after an outage of more than 5 minutes.
  Agents before v0.22.3 do not know coordinator names: they resolve only the
  node-id names and still suffix both a device and a coordinator that share a
  node-id name, so in a mixed fleet such a name resolves differently on old
  and new agents.
- **`mesh` on agent-only hosts.** Self-update does not replace `mesh`. Re-run
  the v0.22.3 installer on a headless agent host to get the Join form that
  takes invite links, the rename key, the coordinator-address key (`c`) and
  the Tunnel row (a Docker host: load the v0.22.3 image, where a join or
  leave restarts the container and ends `mesh tui`). Coordinator hosts get
  the new `mesh` with the coordinator update.
  The coordinator TUI's invite panel says that the new device needs `mesh`
  v0.22.3 for the link and points to the Peers tab (`a`), whose URL + token
  work with every version. On Linux and Windows the desktop client's rename
  controls, its Send-only state and the firewall warning arrive with the
  agent update ("Restart to update"); macOS gets its client from the `.pkg`.
- **Linux desktop client, once.** During the update to v0.22.3 the running
  client is still the v0.22.2 one, whose "Restart to update" starts the old
  client again (see Fixed). Close the client window and open Mokatai Mesh
  again from the applications menu; from then on the pill restarts into the
  new client. (Not needed when
  updating straight to v0.22.5 or newer.)
- **Database.** The `coordinators` table gains `name` and `name_updated_at` at
  the first start, with no data migration: every coordinator starts unnamed.
  Older binaries leave both columns alone, so a downgrade keeps the names; it
  does not keep a coordinator's own mesh IP (see above).

### Known limitations
- **A coordinator's former address that a peer now holds gets no redirect.**
  It takes a coordinator pinned by hand inside the peer range, or a nearly full
  /24. That coordinator's agents whose sticky API URL is the former address
  reach the peer on that port until another URL answers. The fix, a
  replicated list of former coordinator addresses that the peer allocator
  skips, belongs to the subnet-change release (`ROADMAP.md`).
- **A follower that missed a peer delete keeps the deleted device's row** when
  the name is later reused at another address: the row is parked as
  `conflict-<id>`, stays active, and the next election copies it to every
  coordinator. Fixing it needs the peer-delete tombstone (`ROADMAP.md`); a
  confirmed-propagated disable stays the robust way to revoke a device.
- **`POST /rotate-key` on the agent's loopback API cuts the device off** when
  it reaches its coordinator through the tunnel, the usual path since
  overlay-first polling: the coordinator moves the device's /32 to the new key
  before its answer leaves, so the answer never arrives and the device keeps
  its old key. No UI offers key rotation, and `TestRotateKeyNoTunnelGap`
  fails for this reason. Not new in this release.
- **A device that leaves the mesh from its own TUI or client stays listed on
  the coordinator** until an admin deletes it, and keeps its name: a reusable
  invite with that name gives the rejoining device `<name>-2`, and a
  single-use invite with that name fails at enrollment. Delete the old row
  first.
- **A device can hold a removed coordinator's name when that coordinator
  comes back.** The 7-day reservation stops only a device renaming itself,
  and a coordinator that restarts forgets it; an admin rename, a new peer or a
  named invite can take the name at any time. The coordinator gets its name
  back anyway when it is heard from again: v0.22.3 agents then resolve
  `<name>.mesh` to the coordinator and the device to
  `<name>-<last octet>.mesh`, and the leader logs
  `warning: coordinator ... also answers to <name>.mesh; rename one of them`.
  Rename one of the two.
- **iOS gets this release only from a new app build**: the Go core
  (`tools/build-ios-core.sh`) and the bundled client page, and, for the
  re-address support, a change to `PacketTunnelProvider.swift` that keeps the
  tunnel up when the system refuses a change of address. That change has not
  been compiled yet; it needs Xcode on a Mac.
- **Coordinator links dial only the other coordinator's primary WireGuard
  endpoint** (`wg_endpoint`), so two coordinators behind one NAT link only if
  the router does NAT hairpin.
- **Mokatai Mesh assumes `wg0` is its own (#11).** On a host where another
  WireGuard VPN already uses `wg0`, a coordinator takes that interface over
  when it starts: it flushes its addresses and replaces its key and listen
  port. An enrolled agent cannot start while that `wg0` exists (systemd
  retries every 2 s), and one that starts first keeps the other VPN down.
  Both Linux uninstall scripts run `ip link del wg0`, whatever interface
  Mokatai Mesh used. Until #11 is fixed, install Mokatai Mesh only on hosts
  without a foreign `wg0`, or start the coordinator with `--wg-name` set to a
  free name (a systemd drop-in whose `ExecStart` adds it; not `auto`, which
  moves to a new name at every restart). If the other VPN listens on UDP
  51820, also set `MOKATAI_MESH_WG_PORT` in
  `/etc/mokatai-mesh/coordinator.env` to a free port, give
  `MOKATAI_MESH_PUBLIC_ENDPOINT` there (the wizard's Public endpoint) the
  same port and, behind a router, forward that UDP port to this host instead
  of 51820: remote peers and the other coordinators dial the public
  endpoint, not the listen port. Take the `ip link del wg0` line out of
  `uninstall.sh` before running it on that host.
- **A coordinator's public endpoint must be an IPv4 address and port
  (#13).** Agents dial only numeric endpoints, and the coordinator takes
  everything before the endpoint's first `:` as the host of its API URL, so
  the Settings page and the setup wizard refuse a DNS name and an IPv6
  address. A coordinator that starts with such a value from a hand-edited
  `coordinator.env` keeps running and logs a warning: devices set up from a
  QR code can dial a name, agents cannot. Its Settings page keeps that value
  while it is left as it is, and saves other changes.
- **A coordinator that joined a mesh needs its join URL at every start.** If
  it restarts on its own (a crash, a host reboot) while that URL does not
  answer, it does not start, systemd keeps retrying, and after a reboot its
  `wg0` stays without peers. Point `MOKATAI_MESH_JOIN_URL` in
  `/etc/mokatai-mesh/coordinator.env` at another coordinator that answers
  (never this coordinator's own URL, which does not answer yet when the start
  syncs), or remove the line if no other coordinator is left, then restart it.
  The refusal described under Fixed asks only the join URL's `/healthz`, so a
  join target with an empty or older database, or with another internal token
  (#20), still passes, and so does this coordinator's own URL. Starting
  without the join URL is #16. A coordinator started without it no longer
  takes back its registered mesh IP when `coordinator.env` lost it (see
  Added).
- **While a coordinator is stopped through systemd, the devices connected
  to it can reach each other without the ACL rules.** `systemctl stop` or
  `restart`, re-running the installer and the manual `.prev` rollback
  delete the coordinator's nftables table, but its `wg0` keeps its peers
  and the host keeps forwarding, so traffic between those devices goes
  unfiltered until the next start loads the rules: a few seconds in a
  `systemctl restart`, and for as long as the coordinator cannot start,
  such as a joined coordinator whose join URL does not answer. The admin
  page's Restart and Rollback, a Settings save and the updates exit
  without deleting the table, so the old rules stay loaded until the new
  start replaces them. After a reboot `wg0` gets its peers back once the
  start is past the join sync, shortly before the rules load. Not new in
  this release.
- **A coordinator cannot turn IP forwarding on under its systemd unit.**
  The unit's `ProtectKernelTunables=true` makes `/proc/sys` read-only, so
  the coordinator's attempt at every start fails (`warning: could not
  enable ip_forward` in its journal), and forwarding stays as the host set
  it. With `net.ipv4.ip_forward` at 0, nothing gets through between devices
  that reach each other only through that coordinator, to a subnet route
  reached through it, or over the relay between coordinators. Check it with
  `sysctl net.ipv4.ip_forward` on each coordinator host; where it is 0, run
  `sysctl -w net.ipv4.ip_forward=1` and keep it with the line
  `net.ipv4.ip_forward = 1` in a file under `/etc/sysctl.d/`. A host that
  runs Docker or another VPN usually has it on already. Not new in this
  release.
- **A desktop agent picks its prefix length when it starts (#21).** On a
  hand-set `--network-cidr` wider than `/24`, a coordinator endpoint inside
  that network that the agent first hears of after it started (a coordinator
  that joins later, or a new LAN address) is dialled into the agent's own
  tunnel until the agent restarts, which then uses `/24`. Keep coordinator
  endpoints outside a hand-set network.
- **A device follows a coordinator's new address only through a poll that
  reaches it (#14).** A coordinator keeps nothing answering on its old public
  address, WireGuard port or API port, and nothing lists the devices still
  dialling it, so a device that reaches it only through its tunnel is cut off
  until it is given the new address on the device (see Added). Settings asks
  before it saves a new public endpoint or WireGuard port; a new public IP
  from the ISP or an API port changed by hand in `coordinator.env` passes no
  such check. A device set up from a WireGuard config (QR code or wg-quick)
  holds the key and public endpoint of the coordinator that made it: a change
  of either, or that coordinator being down, cuts it off, and a new config
  means deleting and re-creating the device (#18).
- **A device that reaches the coordinators only through its tunnel does not
  fail over (#15).** Its probes of the other coordinators go through its
  hub's tunnel, and its polls ask them only at their public or LAN URLs, so
  while the hub's box or `wg0` is down it waits for the hub. A device that
  reaches another coordinator's API at such a URL moves there at its next
  poll.
- **A pushed agent build that starts and then dies strands the device
  (#19).** The agent goes back to its `.prev` binary only when it cannot start
  the new one at all; a build that crashes after it started is restarted by
  the service manager and never polls again, so a fixed push cannot reach it.
  Move `mokatai-mesh-agent.prev` (`mokatai-mesh-agent.exe.prev` on Windows)
  back over the agent, or reinstall.
- **On Windows the agent turns IPv4 forwarding off on every network adapter
  (#12).** At every poll that reaches a coordinator (every 30 s) on a device
  that routes no subnet of its own, and when the agent stops, it sets
  forwarding off on every IPv4 adapter of the PC, those Mokatai Mesh does not
  own included (Hyper-V or WSL vEthernet adapters, Internet Connection
  Sharing, another VPN); a device that routes a subnet turns it on for all of
  them. Something else on the PC that needs forwarding can stop working while
  the agent runs. Since v0.20.0.
- **Open problems this release leaves as they were.** Devices of a
  coordinator that comes back with a new WireGuard key at the same API URL
  keep its old key and do not reconnect on their own (#17). Coordinators
  whose internal tokens differ refuse each other's heartbeats, votes and
  replication (#20). A leader cut off from the majority keeps leading while
  the majority elects another (#22).

## v0.22.2

Reconnect-at-home fix for peers behind a router without NAT hairpin. Adds
one agent state-file field (`seen_lan_endpoints`); no other wire changes.
Coordinator and agents should both move to this release.

### Fixed
- **A peer that polled the coordinator while away could never reconnect once
  back on the coordinator's own LAN behind a router without NAT hairpin.** Two
  halves. Agent: the v0.21.2 coordinator withholds its LAN (RFC1918) WireGuard
  endpoints from a peer it observes as remote, so the agent committed a
  public-only endpoint list — and at home the public address is unreachable for
  both WireGuard and the HTTP API, leaving no way to learn the LAN endpoint
  again (`poll: no reachable coordinator (tried 1)` every 30 s; the sticky
  endpoints only remember the last address that *worked*). The agent now
  remembers every LAN endpoint a coordinator has ever advertised
  (`seen_lan_endpoints` in the state file, `internal/agentcore/lanmemory.go`)
  and folds them back in as candidates: always in the `/config` URL fallback
  chain, and in the WireGuard endpoint ring when the current path is stale or
  the host just changed networks. They are deliberately left out of the
  periodic healthy-tunnel "revert to preferred" check, so a remote peer never
  re-tests a LAN endpoint on a timer (the flap the coordinator filter was
  added to stop). Coordinator: the same-site/remote decision used the peer's
  last wg0-observed source even when that handshake was days old; it now
  prefers the `/config` request's own source address once the observation is
  older than 3 minutes (ignoring loopback and overlay sources, which cannot
  place the peer), so a peer polling from the LAN gets its LAN endpoints back
  before its first LAN handshake.

## v0.22.1

A follow-up to v0.22.0 that closes a one-time bootstrap gap in the client
self-update. No wire changes.

### Added — iOS (on the 0.22.1 line; no desktop re-release)
- **iPhone/iPad client** (`ios/`, design
  `docs/superpowers/specs/2026-08-25-ios-agent-design.md`): a NetworkExtension
  packet-tunnel provider that runs the *same* agent — the Go core is built as
  `MokataiCore.xcframework` by `tools/build-ios-core.sh` from `cmd/ioscore` —
  and an app whose entire UI is the desktop client's `cmd/client/web`, hosted
  edge-to-edge in a WKWebView (bottom tab bar on the phone, brand logo as the
  app icon). The page's own logo switch, Join form, Transfers and Settings/
  Leave drive everything; the app just supplies the tunnel and, while the
  tunnel is off (no agent process exists then), answers the agent's verbs
  itself (`AppBridge`: `/status` as paused, `/resume`/`/pause` = tunnel
  on/off, `/enroll`, `/leave`, `/logs`, `/transfers`), forwarding to the
  extension when connected. Peer node only — coordinators stay desktop/
  server. Enroll from the join page's "Open in Mokatai Mesh" deep link or a
  pasted invite link; hub route through the coordinator; endpoint probing;
  file transfers (accepted files land in the Files app). v1 is hub-only (no
  direct peer paths) and has no `.mesh` DNS yet. Works against an unmodified
  v0.22.1 coordinator. Verified on-device: enroll, tunnel, LAN/hairpin
  endpoint flip, Wi-Fi↔cellular roam, transfers both ways, leave.
- **`internal/agentcore`** — the agent's control loop extracted from
  `cmd/agent` into an importable package behind a small `Platform` seam
  (`DesktopPlatform` is the previous behaviour verbatim). `cmd/agent` is now
  a thin main. No wire or state-file change for desktop agents, which is why
  this ships under the existing 0.22.1 version rather than a new tag —
  deployed 0.22.1 agents and coordinators need no update.
- **Overlay-first `/config` polling** (agent; reaches desktop agents at their
  next release): the coordinator's own overlay address on the API port
  (`http://10.77.0.1:8080` by default) joins the poll chain right behind the
  sticky endpoint, so an agent that can reach the coordinator over WireGuard
  but not its public/LAN API port (the phone on cellular; a LAN host without
  NAT hairpin) still polls — encrypted, inside the tunnel. Whichever URL
  answers first stays sticky, so desktop behaviour only changes when the
  sticky URL fails. Every coordinator HTTP call now goes through one
  `Platform`-routed transport (`Platform.DialContext`); on iOS overlay dials
  are bound to the utun.
- `wgagent`: `Interface.TUNFile` (wrap a host-owned tunnel fd) and an `ios`
  datapath that never shells out; `WriteHosts`/`TeardownHosts` are no-ops on a
  platform without a hosts file.
- Web client: `AGENT_BASE` overridable (`window.__MOKATAI_AGENT_BASE__`),
  hints keyed on `window.__MOKATAI_PLATFORM__`, `html.ios` phone layout in
  `style.css`, `viewport-fit=cover`, `consumeDeepLink()` honours an optional
  `coord`, and file sends read the file into memory on iOS.

## v0.22.0

Seamless client updates, a consolidated peer GUI, and two peer-status datapath
fixes. Folds in the v0.21.2 coordinator endpoint-flapping fix (never published
on its own). Wire change is additive (`/config` peers gain `os`/`version`/
`last_handshake_ts`).

### Added
- **The desktop GUI client now updates itself — via the agent, silently.** The
  client shipped inside the agent's release archive as a sibling, but self-update
  only ever extracted the agent, so GUI changes never reached a machine without a
  reinstall. The agent's `selfUpdate` now also lifts the client out of the SAME
  verified archive and swaps it in lockstep (rename-aside, works while the client
  runs; Linux/Windows siblings, macOS app-bundle path), BEFORE swapping itself so
  a client failure aborts with no version skew. The privileged agent does the
  write (no elevation prompt); the running client detects the skew (its injected
  build version vs the agent's `/status.version`) and shows a one-click **Restart
  to update** pill that relaunches into the new binary. macOS still gets its
  client via the `.pkg` (that binary only builds on a Mac); the darwin agent-swap
  skips gracefully until a Mac-built client is bundled into its tarball.
- **Per-peer OS + agent version + coordinator-observed liveness in `/config`.**
  `api.PeerEndpointView` gains `os`, `version`, and the coord's own wg0
  `last_handshake_ts`, plumbed through to the agent's `/status` so the client can
  render a coordinator-style "who's online" list without admin access.

### Changed
- **Client GUI consolidated from 8 tabs to 4:** Dashboard · Mesh · Transfers ·
  Settings. Dashboard drops the coordinator tiles (keeps Network + Agent version)
  and adds the who's-online list; Mesh merges the old Peers + Coordinator tabs;
  Settings merges Routes + Logs + About; Topology is retired from the client
  (it stays in the coordinator admin UI). Old hash routes redirect.

### Fixed
- **Peers no longer "flap to coordinator-only", and an offline peer no longer
  shows online.** `/status.peers` was built purely from the live wg device, so a
  hub-only or momentarily-demoted peer (no direct `/32`) vanished, and an
  unrouted candidate was blanket-forced to `online`. The agent now sources the
  peer list from the coordinator's stable roster (retained from `/config`),
  merges live wg stats onto it, and classifies each peer's liveness from our own
  fresh probe OR the coordinator's observation — so a hub-only peer stays online
  while a genuinely dead peer decays to offline.
- **Coordinator no longer advertises its LAN endpoints to remote peers** (the
  v0.21.2 fix): a remote peer could rotate onto an unreachable RFC1918 coord
  endpoint and thrash the tunnel ("rotating coord endpoint … overlay probe
  stale"). Same-site peers still receive the LAN endpoints.
- **Admin UI: the page title no longer renders behind the hamburger** when the
  sidebar is collapsed.

## v0.21.1

macOS self-update + installer hardening (fast-follows from a v0.21.0 review).
No wire-contract change; the agent binary gains a darwin-only guard and a
cross-platform rollback improvement.

### Fixed
- **Self-update refuses an unsigned darwin binary before installing it.** The
  sniff checked Mach-O magic bytes but not the code signature. On arm64 macOS,
  AMFI SIGKILLs a binary with no `LC_CODE_SIGNATURE` at exec — and since the
  swap + re-exec had already happened, launchd `KeepAlive` would restart the
  dead image forever with no way back. The agent now parses the Mach-O load
  commands and refuses the swap unless the ad-hoc signature is present (Go
  auto-signs darwin builds; this catches a signature-stripped or wrong-toolchain
  build slipping through). Latent in v0.21.0 — the shipped binary was correctly
  signed — but a genuine fleet-bricking guard for every future darwin release.
- **Self-update rolls back if the re-exec fails.** If exec of the new binary is
  refused (e.g. AMFI on darwin), the still-alive old process now restores the
  `.prev` binary to disk, so the next restart boots the known-good version
  instead of crash-looping on the swapped image.
- **macOS `.pkg` postinstall waits for launchd before bootstrapping.** `bootout`
  is asynchronous; with `KeepAlive=true` the old daemon could still hold the
  label when the immediately-following `bootstrap` ran, failing the install
  under `set -e`. The postinstall now polls until the label clears (mirroring
  the Windows installer's stop-wait), then bootstraps with one retry.

## v0.21.0

The Mac joins the mesh. First release with a third first-class peer OS;
no breaking wire changes (the enroll `os` field is additive).

### Added
- **Native macOS agent (Apple Silicon).** The mesh's third first-class peer
  OS. `internal/wgagent` grows the darwin datapath (P2P utun address alias +
  explicit connected route, `route`/`netstat`-based subnet-route consumption
  reusing the OS-agnostic reconcile planner and collision guard, kernel-
  assigned `utunN` naming); self-update learns tar.gz + a Mach-O sniff
  (darwin previously hit the accept-anything default — an HTML error page
  would have been renamed over the daemon); MagicDNS works via the existing
  /etc/hosts path. The installer is a double-clickable **`.pkg`** — launchd
  daemon with KeepAlive plus the native **Mokatai Mesh.app** client in
  /Applications (built on a Mac by `tools/build-darwin-pkg.sh`; manifest key
  `agent_darwin_pkg` mirroring `agent_windows_setup`; headless installs use
  `sudo installer -pkg … -target /`). No bash installer for macOS by design —
  the invite page tells Mac users to install the pkg and paste the invite
  into the app. `mokatai-mesh-vX.Y.Z-agent-darwin-arm64.tar.gz` still ships,
  but only as the self-update artifact (key `agent_darwin_arm64`,
  cross-compiled pure-Go on the Linux release box — the Windows
  zip/setup.exe split, replayed). The client's "start the agent" hints are
  now per-OS. Design: docs/superpowers/specs/2026-07-21-darwin-agent-design.md.
- **Enroll now carries the agent's OS.** Previously the coordinator learned a
  peer's OS only from its first `/report`, while arch arrived at enroll — so
  during an active update push a fresh darwin/arm64 peer would be offered the
  (published) `agent_linux_arm64` tarball every poll until then. `/enroll`
  requests include `os`; the coord persists it and replicates it with the
  enroll snapshot (which now also carries arch/flavor instead of going stale
  until the first report). `?default_os=darwin` accepted on push-to-peers.

### Fixed
- **`GET /agent-binary` could serve a cross-OS binary.** The handler's
  fallback candidates (the coord's own agent binaries) ignored the `os`/`arch`
  query params, so a request for a not-staged platform silently downloaded a
  Linux ELF that installs cleanly and can never exec. Generic fallbacks now
  apply only when the request matches the coord host's platform; anything
  else 404s and the bootstrap's `curl -f` aborts cleanly.
- **`mesh tui` Logs screen off-Linux.** It unconditionally exec'd
  `journalctl`; on macOS/Windows the agent screen now polls the agent's
  loopback `GET /logs` ring (the same source the desktop client uses).
- **Linux agent uninstaller prompted about the wrong state dir**
  (`/etc/mokatai-mesh-agent`; enrollment state lives in `/etc/mokatai-mesh`).
## v0.20.8

The logo becomes the switch. Desktop-client-only release — no agent,
coordinator, or wire-contract changes (the agent/coord binaries are rebuilt
with the new version string but are functionally identical to v0.20.7).

### Changed
- **The desktop client's Status hero is now the animated mesh logo, and the
  logo is the connect/disconnect switch.** The static ring + button are gone.
  The logo's nodes, spokes, and core light up in one status color — green
  connected (nodes breathe, data flows along the spokes, the core beats),
  amber while handshaking (a sweep runs around the ring), orange idle, red
  disconnected, grey when off — driven from `/status` (paused, then handshake
  age). Tapping the logo (or Enter/Space — it is a keyboard-operable button)
  toggles pause/resume, with an optimistic flip so it feels instant. The view
  updates the logo in place on the 2s poll, so animations never restart
  mid-breath. Honors `prefers-reduced-motion`.

### Note
The desktop client GUI does not self-update — only the agent daemon does. This
release reaches a machine when its user re-runs the v0.20.8 installer (or
installs fresh); the download page and `setup.exe` carry it.

## v0.20.7

Desktop on/off toggle, a real Logs fix, and admin-UI polish. No wire-contract
change; the one new `/status` field is additive.

### Added
- **Tunnel on/off toggle (pause/resume).** The desktop client's old "How to
  disconnect…" info popup is now a real Disconnect/Connect switch. `POST /pause`
  drops all WireGuard peers so no traffic flows but keeps enrollment; `POST
  /resume` reconnects in seconds. The paused state is persisted (a VPN toggle
  stays where you left it) and surfaced in `/status`; both the poll and probe
  loops honor it so nothing re-establishes the tunnel while it's off. Verified
  end-to-end on a live Windows agent (pause → coordinator sees 100% loss;
  resume → ~1 ms). Bonus: `/resume` is a one-click reconnect for an agent whose
  tunnel has wedged.

### Fixed
- **The client Logs view was always empty on the Windows service** ("Logs never
  worked"). The in-process log ring was tee'd as `MultiWriter(os.Stderr, ring)`
  — stderr first. Under the Windows service there is no valid stderr handle, its
  write errors, and `io.MultiWriter` stops at the first error, so the ring never
  captured a line and `GET /logs` returned an empty body. Reordered to
  `MultiWriter(ring, os.Stderr)` (the ring never errors; a failing stderr only
  skips the console copy). The client also now shows an explicit "no output yet"
  state for a genuinely-empty ring and drops the Linux-only `journalctl`
  fallback that was useless on the Windows-heavy desktop.
- **Admin sidebar didn't collapse fully.** The hamburger left a 37px sliver: a
  zeroed grid track can't shrink the sidebar's padding + border (box-sizing),
  so its background showed through. Zeroed them in the collapsed rule.

### Changed
- **Removed the outdated "Add peer" modal** from the Peers page (Name+Role →
  enrollment command) and its dead JS. The top-bar **Invite** flow (shareable
  link) is now the single in-UI way to add a peer or coordinator; the raw
  `POST /admin/peers` create is untouched (the `mesh` CLI and TUI still use it).

## v0.20.6

Admin UI consolidation + Windows subnet routes + contact details. No wire-
contract change; drop-in over v0.20.x.

### Added
- **Windows subnet-route consumption.** `syncInterfaceRoutes` was a no-op on
  Windows, so a Windows peer could never carry traffic for an approved DirectOK
  subnet route — WireGuard AllowedIPs only pick which peer to encrypt to; the OS
  still needs a real route pointing the subnet at the wg interface. Windows now
  installs these via Net-Route cmdlets (`New-/Remove-/Get-NetRoute`, ActiveStore,
  re-synced every poll), reaching parity with the Linux `ip route` path. A
  **proactive route guard** refuses any advertised CIDR that overlaps a network
  this machine is already on (its LAN, a docker bridge, …) so it can never hijack
  local traffic into the tunnel — the Windows analog of the Linux "File exists"
  guard, built on the cross-platform `internal/localnet`. The reconcile planner,
  command builders, and parser are unit-tested on Linux; the command forms and
  route-table exclusions were validated on a live Windows 11 box.

### Changed
- **Admin UI: eleven tabs → three.** The coordinator admin SPA's flat nav is now
  a collapsible sidebar with three accordion groups — **Dashboard** (Overview,
  Peers, Cluster, Topology), **Access** (Rules, Routes), and **Settings**
  (Tokens, Audit, Logs, Updates, Settings) — with a hamburger to hide the
  sidebar (persisted; auto-collapsed on narrow screens). Leaf routes are
  unchanged (`#/peers`, `#/tokens`, …), so bookmarks keep working and no
  individual view was rebuilt. Headless coordinators get this automatically (the
  SPA is served from the same embedded assets regardless of build flavor).
- Support contact is now **support@mokatai.io** across the license, all three
  package READMEs (which previously carried no contact at all), the installer's
  Add/Remove Programs entry (a "Support" link), and the website. The Windows
  installer's Publisher / copyright now read **Mokatai LLC** to match the
  license and a future signing certificate.

### Fixed
- Admin SPA: a manually-opened nav group was snapped shut by the periodic
  background refresh (the auto-open-active-group call ran on every silent
  re-render tick, not just navigation). Auto-open now fires only on real
  navigation.

## v0.20.5

Finalizes the license and makes the Windows installer the download customers
actually get. Binaries are unchanged from v0.20.4.

### Fixed
- **The Windows download was still the zip.** v0.20.4 built and published a
  `setup.exe` but never added a manifest key for it, so the download page —
  which renders from the manifest — kept serving the zip. The whole point of
  shipping an installer was therefore unreachable by customers. The manifest
  now carries `agent_windows_setup` (website-facing only, like the docker keys:
  no self-updater resolves it, native agents still update via the zip), and the
  download page offers the installer by default with the zip retained as a
  secondary option for airgapped or scripted installs.
- **The shipped LICENSE still contained its drafting placeholder.** The
  governing-law section read `[JURISDICTION — ______]`, and since the installer
  displays `LICENSE.txt` on its license page, customers would have been shown an
  unfinished legal document. The license is now complete: Mokatai LLC, governed
  by the laws of the State of Washington, with venue in King County.

## v0.20.4

Windows gets a real installer, and the product gets a license. No wire-contract
or datapath changes — this release is packaging, licensing, and install/uninstall
correctness.

### Added
- **Windows `setup.exe`** (`pkg/windows-installer.nsi`). Replaces the
  `install.bat` / `uninstall.bat` pair, which read as untrustworthy to
  customers, could not elevate themselves (forcing a manual "Run as
  administrator"), and left Windows with no record that the software existed.
  The installer requests elevation through the normal **UAC consent prompt**,
  shows the license, registers an **Add/Remove Programs** entry (so Windows
  Settings can uninstall it, silently, like any other app), upgrades in place
  over a running install, and preserves enrollment state so a reinstall rejoins
  the mesh without re-enrolling. Built natively on Linux via `mingw32-nsis`, so
  releases stay self-contained — no Wine, no dependency on a Windows host. The
  zip is retained for airgap and manual installs.
- **`LICENSE`** — Mokatai Mesh is proprietary software, licensed by Mokatai LLC.
  Until now the repo declared no license at all.
- **`THIRD-PARTY-NOTICES.md`** — generated by `tools/gen-third-party-notices.py`,
  reproducing all 54 bundled module licenses (40 MIT, 14 BSD) as their
  attribution clauses require. The generator also acts as a compliance guard:
  it fails if a GPL/AGPL/LGPL/MPL dependency ever enters `vendor/`, which would
  be incompatible with proprietary distribution.

### Fixed
- **Uninstalling made reinstalling impossible.** Four causes, all confirmed
  against a live Windows box that was found in exactly this state:
  the scripts killed a process named `agent` while the real image is
  `mokatai-mesh-agent`, so a live agent survived every cycle holding its binary
  open; `sc.exe delete` ran without waiting for the service to reach STOPPED,
  leaving it *"marked for deletion"* so the next `New-Service` failed with "the
  specified service already exists"; the uninstaller never stopped the client
  GUI, which locked `mokatai-mesh-client.exe` and blocked removing the install
  directory; and every removal used `-ErrorAction SilentlyContinue` before
  unconditionally printing "Done.", so a failed uninstall was indistinguishable
  from a clean one. Both scripts now wait on real state instead of fixed sleeps,
  verify each step, report exactly what was left behind, and exit non-zero.
- **No package shipped a license.** The only legal document in the Windows zip
  was Wintun's, which states "Software is owned and copyrighted by WireGuard
  LLC" — true of `wintun.dll`, but with nothing scoping it, it read as though
  WireGuard owned this product. Every package (coordinator, agent, Windows) now
  ships `LICENSE.txt` and `THIRD-PARTY-NOTICES.md`, the notices state
  explicitly that Wintun's terms cover only the DLL and that WireGuard LLC
  neither owns nor endorses this software, and `build-dist.sh` refuses to build
  a package without both.

## v0.20.3

Windows datapath repair + topology liveness accuracy. The Windows agent could
not pass overlay traffic in *either* direction; both causes are fixed and were
verified end-to-end against a live Windows peer (0% -> 100% ping success, with
the coordinator's receive counter going from handshake-only noise to real
traffic). No wire-contract changes — the single new report field is
additive/omitempty, so this is a drop-in rolling update.

### Fixed — Windows agent (overlay traffic was completely broken)
- **Nothing could be sent.** The wintun adapter's address was assigned with
  `-SkipAsSource $true`, which excludes an address from Windows' outbound
  source-address selection. The overlay IP is that adapter's ONLY address, so
  the tunnel had no usable source and every send failed with
  `PING: transmit failed. General failure.` Symptom signature: WireGuard
  handshakes stayed fresh (they are generated by the userspace device, not the
  IP stack) while the node transmitted nothing — it looked online but moved no
  data. Present since the initial commit. Now set to `$false` EXPLICITLY, so a
  stale flag left on a previously-assigned address is cleared, not inherited.
- **Nothing could be received.** Windows classifies a freshly-created wintun
  adapter into the restrictive Public profile and drops every peer-to-node
  packet, so peers' traffic arrived over the encrypted link and was silently
  refused. The agent now installs an inbound allow rule scoped to the tunnel
  interface only (`-InterfaceAlias`), so it can admit nothing that did not
  already arrive encrypted and authenticated through WireGuard — deliberate
  parity with the Linux agent, which has no host firewall on `wg0`. The
  coordinator's ACLs remain the policy authority. Best-effort by design: a
  failure warns rather than blocking the interface from coming up, since a
  send-only tunnel beats no tunnel.
- **The Windows datapath now has automated coverage at all.** Its address and
  firewall PowerShell is built by pure, untagged command generators
  (`setaddr_windows_cmds.go`, `firewall_windows_cmds.go`) that are unit-tested
  on the Linux CI box — the pattern `router_windows_cmds.go` already
  established. The SkipAsSource defect survived from the initial commit
  precisely because nothing exercised this path.

### Fixed — topology
- An idle but perfectly healthy direct peer-to-peer link rendered as a solid
  RED edge in the admin topology view. The coordinator colored direct edges
  purely from WireGuard handshake age (>5m = down), but WireGuard only
  rehandshakes on traffic or rekey, so a direct tunnel that is simply quiet
  ages out while remaining fully alive. The agent already knew better — its
  active overlay probe is the authoritative liveness signal, which is why the
  client GUI and TUI showed the same peer green — but `DirectPeerReport`
  shipped only the handshake timestamp. It now also carries `last_probe_ts`,
  and the edge is colored by the FRESHER of probe and handshake. Older agents
  omit the field, so this degrades cleanly to the previous behavior.
  (Edge *color* is liveness; direct-vs-hub is the separate solid-vs-dashed
  axis — a healthy relayed link is dashed green, not red.)

## v0.20.2

Hardening + subnet-route safety + a Docker agent image. Two streams of work
land together: a full correctness audit of every surface, and new
subnet-routing safety plus a container distribution for the agent. No
wire-contract changes — drop-in compatible with v0.20.x during a rolling
fleet update (new API fields are additive/omitempty).

### Added
- **Subnet-route collision guard.** A coordinator refuses to install a hub
  kernel route for an approved CIDR that collides with one of its own
  connected networks (or is already owned by another interface), and an
  agent refuses an approved route that overlaps its local networks — both
  surface the conflict instead of silently blackholing traffic. The admin
  UI shows per-route conflict badges and warns at approval time. Backed by
  a new `internal/localnet` connected-subnet detector.
- **Prove-before-route direct peers.** A direct peer `/32` is installed only
  after a handshake to that peer is actually proven, via a candidate state
  machine (`cmd/agent/directpath.go`) — so traffic is never routed down a
  direct path that hasn't been confirmed reachable.
- **Agent Docker image.** `build-dist.sh --docker` builds per-arch,
  offline-loadable agent container images (`pkg/docker/`); the image runs
  with `--no-self-update` and updates by image tag, and the tarballs join
  the release manifest + R2 upload. New `--no-self-update` flag gates the
  in-place binary swap for any managed deployment.

### Fixed — coordinator & cluster
- **Invisible quorum deadlock.** A dead coordinator's row kept counting
  toward election quorum but was hidden from the UI, and the reaper that
  evicts it is leader-only — so one ghost row could block all elections
  with no UI recovery. `GET /admin/cluster` now reports the true member
  count and (with `?all=1`) surfaces stale rows, and a new admin-only
  `DELETE /admin/cluster/{node_id}` evicts a dead coordinator even with no
  leader elected.
- Key rotation no longer bricks a peer if the WireGuard call fails
  (validate → pre-resolve → commit → roll back); enrollment validates the
  pubkey before consuming the one-time token/invite; per-coordinator
  actions (`/admin/settings`, `/admin/restart`, `/admin/rotate-admin-token`)
  act on the coordinator you addressed instead of the leader; a role change
  recompiles the ACL immediately.
- Two database TOCTOUs closed (monotonic transfer-state, single-use
  join-code redemption) with self-guarding conditional UPDATEs;
  `DeletePeer` no longer orphans a peer's tags; elections ignore vote
  replies from evicted coordinators; setup-mode auth is constant-time.

### Fixed — self-update
- Version comparison was lexicographic, so `v0.19.13` sorted *older* than
  `v0.19.4` — self-update silently stopped offering upgrades across
  multi-digit releases. Now compares numerically per component. The tarball
  download is bounded by a timeout (a stall used to wedge all future
  installs) and the staged tarball is cleaned up.

### Fixed — agent
- Closed a data race on the agent's own public key across the poll, report,
  and apply paths; reports and key rotations use the sticky endpoint the
  poll loop learned; state is persisted before a self-update re-execs;
  transfer-accept surfaces a coordinator rejection instead of reporting
  success; enroll/rotate calls are bounded so a dead coordinator can't hang
  the GUI. MagicDNS hosts writes now survive the systemd sandbox.

### Fixed — ACL & replication
- An IPv6 CIDR ACL rule compiled to invalid nftables that failed the
  **entire** atomic apply (dropping all enforcement); IPv6 destinations now
  emit `ip6 daddr`. Replication delivers mutations to each replica in order
  (per-target FIFO worker) instead of racing per-mutation goroutines.

### Fixed — UIs (admin SPA, client GUI, TUI)
- Admin SPA: audit-log pagination works (was capped at 50 rows); admin-only
  token controls are no longer hidden from real admins; the welcome wizard
  no longer stomps open modals; the Activity poller stops on navigate-away;
  the refresh tick stops wiping focused dropdowns and the peer search; and
  outstanding invites can be listed and revoked.
- Client GUI: the Connect/Disconnect button no longer calls a nonexistent
  endpoint; `--token` uses the URL fragment (not a leak-prone query); a
  transfer-id injection pattern was removed; a timed-out enrollment
  re-enables the Join button.
- `mesh tui`: fixed a timer leak that spawned a parallel poll on every
  refresh across six screens; action errors no longer flash and vanish; the
  log viewer's scroll/follow behaves; long names no longer garble.
- `mesh` CLI: usage strings show flags before positionals (the order the
  parser accepts); several error paths report accurately.

### Housekeeping
- Removed dead code across every surface; corrected doc drift (RBAC role
  names, component paths, CLI features that don't exist); finished lingering
  pre-rebrand `UTM_*`/`utm-r2` renames in `run.sh`/`setup.sh`/`render-logo.py`/
  `publish-release.sh` (with back-compat); fixed a test that could deadlock
  CI and a `.gitignore` that let a build artifact slip in.

## v0.20.1

Peer-surface parity. The v0.20.0 feature work (file transfer, MagicDNS,
subnet routes, live topology) had only landed in the coordinator's admin
UI; the two peer-facing surfaces — the desktop client GUI and the
`mesh tui` — were stale forks that never received it. v0.20.1 brings both
up to parity, all driven through a single extended agent loopback API.

### Agent loopback API
- `/status` now retains the reachable **subnet routes** and adds per-peer
  **health** (`online` / `idle` / `offline`, derived from the active
  overlay probe with a WireGuard-handshake-age fallback) plus
  `last_probe_ts`.
- New cross-platform **`GET /logs`** backed by an in-process ring buffer
  tee'd onto the logger — works on Windows/macOS where journald is absent
  (the desktop client is Windows-heavy).
- `TransferView` carries `from_name` / `to_name` so a peer can show a
  counterparty's display name (peers see only pubkeys, never the numeric
  peer ids).

### Desktop client GUI (`mokatai-mesh-client`)
- **File transfer** screen: send (recipient picker + file) and
  accept/reject incoming.
- **Topology** link view with live per-peer health.
- **Routes** view of reachable subnets; **MagicDNS** `<name>.mesh` column
  on the peers table; a working **Logs** view; and a pending-transfer
  count badge.

### mesh TUI
- New **Transfers / Topology / Routes** tabs and the MagicDNS column on
  the agent side. The coordinator side is unchanged — **ACL management
  stays coordinator-only** (the agent is never sent raw rules; the v0.20
  no-leak stance is preserved).

### Note
The agent self-update ("push to mesh") swaps only the agent **daemon**
binary. The GUI (`mokatai-mesh-client`) and TUI (`mesh`) are separate
binaries in the dist — installing this release on a peer box (re-running
the agent package install) is what brings the new GUI/TUI to that box.

## v0.20.0

The first big public release. v0.20.0 consolidates the entire
v0.19.4 → v0.19.13 development train plus a cross-cutting security
hardening pass. Highlights, by the point release that introduced them:

### Platform & clustering
- **Foundation + layered test harness** (v0.19.4): unit / integration
  (netns + kernel-WG + nftables) / system (podman install+enroll) / gui
  (chromedp) suites; production hardening.
- **Reachability-aware path selection** (v0.19.5): active overlay
  probing, private-over-public + direct-over-hub preference, fast-fail
  and revert-to-preferred.
- **Flat auto-electing multi-coordinator cluster** (v0.19.6): Raft-style
  leader election, quorum-safe leader writes, replicate-all to every
  coord, agent multi-coord failover.

### Policy & connectivity
- **ACL spine + subnet routing** (v0.19.7 / v0.19.8): hub-enforced
  tag→tag and tag→CIDR rules with port/proto and a default policy;
  coord-approved advertised subnet routes.
- **MagicDNS v1** (v0.19.9): hosts-file sync giving every peer a stable
  `<name>.mesh` name, ACL-filtered per peer.
- **RBAC + audit log** (v0.19.10): scoped admin tokens
  (viewer / operator / admin) and an append-only audit log of privileged
  actions.
- **Peer lifecycle** (v0.19.11): disable / expiry / key-rotation that
  propagate cluster-wide and tear down access immediately.

### Visibility & data
- **Topology visualization + live link telemetry** (v0.19.12).
- **File transfer** (v0.19.13): coordinator-relayed, ACL-governed
  store-and-forward file send (≤1 GiB) with an accept-prompt receive.

### Security hardening (pre-launch review)
A cross-cutting review closed 13 findings, including:
- auth lifecycle gate so disabled/expired peers can't authenticate;
- redeemable secrets (invites / join codes) kept out of the audit log;
- agent loopback CSRF guard (Host/Origin allowlist + custom-header
  requirement on mutating routes);
- admin-SPA XSS fixes plus clickjacking / nosniff headers and admin-token
  scrubbing from the URL;
- subnet-router route-to-ACL coupling (demote to hub-only when a route
  isn't direct-ok);
- replication merge made set-once so a failover can't un-revoke or
  un-consume a credential;
- per-peer transfer quota with a size-lie-proof disk guard;
- file-send honoring peer lifecycle and immediate expiry teardown.

### Fixes
- Installer: fixed a coordinator crash-loop from systemd not expanding
  `${MOKATAI_MESH_PREFER_LEADER:-0}` (env-default parsing + flag removed
  from the unit).
- Coordinator: upload handler no longer truncates large file uploads on
  the 30s read timeout.

### Packaging
- The Windows agent zip now ships the full webview desktop client. The
  cross-build previously failed on a case-sensitivity mismatch
  (Microsoft's `WebView2.h` includes `"EventToken.h"`; mingw-w64 ships it
  lowercased) — fixed with a case-bridge shim on the build host.

### Known limitations
- See `ROADMAP.md` for the deferred backlog (Windows code-signing, macOS
  packaging, ARM webview GUIs, exit-node consumption, router-side ACL,
  peer-auth identity proof, observability).

## v0.17.x and earlier

Pre-train single-coordinator releases (invite onboarding, in-UI
self-update, cross-arch builds). See `git log` for details.
