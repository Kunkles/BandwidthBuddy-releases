# Changelog

BandwidthBuddy shows where your drives are plugged in, how fast each
offload route is, and how to cable the cart.

## 0.2.3 — 2026-12-08

### Fixed
- **Offload times were about half the real ones.** They counted the copy
  and stopped. With Verify set to Destinations + Source, Silverstack then
  reads the card and every copy back, and the card stays in the reader
  until that passes. Every time in the Silverstack plan now includes that
  pass and says how it splits: minutes copying, minutes verifying.
- With MD5 required, times are held to the speed of one MD5 stream on
  this Mac, which is slower than most of the drives.
- With no card reader connected, the plan assumed a 3 GB/s card, which no
  common card reaches. It now assumes 1.5 GB/s.

### Changed
- **Max Reading and Max Writing follow the drive's speed.** Every drive
  was given 1 and 1. A drive faster than a card has speed left over that
  a second offload can use, so the limits are now the drive's speed
  divided by what one task moves (one card, or one MD5 stream), rounded
  up, to a most of 8. Hard drives stay at 1. Each drive's write and read
  speed is shown beside its limits, marked measured or estimated.
- **Several card readers.** With two or more cards connected, the plan
  sizes everything for the cards coming off together. A drive that can't
  keep up with all of them goes in the nested Backup, so the later cards
  don't queue behind it. Two new times are shown: when the last card is
  released, and when every copy of every card is finished. If the slow
  drives are on separate ports, the plan says to fill them in one pass
  instead of one at a time.
- A plan with one destination is called a single-destination backup.

## 0.2.2 — 2026-12-08

### Changed
- **The Silverstack plan is written for Silverstack 9.** It described the
  Offload Wizard, with its Cascading Copy checkbox and 1st and 2nd Run,
  which Silverstack XT and Lab 9 replaced with the workflow configuration
  window. The plan now gives the steps for that window: a Backup activity
  with its destinations, and for a cascading copy a second Backup nested
  under the first. Settings use the names Silverstack 9 shows: Checksum
  (XXH64 or MD5), Verify, Job execution, and the MHL type and history
  chain.

### Added
- **Volume settings.** Silverstack 9 decides how many tasks run at once
  from limits on each drive, set in the Jobs tab. The plan now lists Max
  Reading and Max Writing for every card and drive, and whether the drive
  a cascading copy reads from should allow reading and writing at the same
  time. That last choice comes from the ports: a drive that shares a
  cable with the drives it feeds is set to one or the other.


### Fixed
- **Sidebar names.** The screen list down the left showed only icons;
  Guided Setup, Rig, Speed Tests, Results & Advice and Silverstack Plan
  are named again.
- **The walkthrough no longer covers the screen.** It sat over the
  bottom-right corner, on top of the drives and buttons it was describing.
  It is now a bar under the screen, which scrolls above it, and Next
  stays in one place from page to page.

### Changed
- A first window opens larger, with room for the Mac, a row of drives
  and a chained drive under them. A window you have already sized keeps
  its size.

## 0.2.0 — 2026-11-18

### Added
- **Walkthrough.** Opens on first launch and any time from Help ›
  BandwidthBuddy Walkthrough. It runs on a practice cart, so nothing it
  shows touches your drives, and takes you through Guided Setup, the rig,
  a drive that keeps dropping, and the Silverstack rundown.
- **One device per bus.** The walkthrough opens with the idea the whole
  app is built on: every Thunderbolt port is its own bus, so give each
  busy device its own port if you can help it, and share a cable only
  where it costs nothing: a card reader with one destination, or slow
  media on a hub. The Layout step in Guided Setup leads with the same
  rule.

### Changed
- The question about checking for updates automatically is now a page of
  the walkthrough rather than a dialog on first launch. Skip the
  walkthrough before reaching it and you are asked once when it closes.
- Leaving the demo rig clears its drives straight away instead of when
  the scan of your own finishes.

## 0.1.0 — 2026-11-18

First release.

### Added
- **Guided Setup.** The first screen walks you through it: say what each
  drive is (card reader, daily shuttle, larger backup), test everything
  as it's plugged in, see where each drive should go and why, move them,
  and test again for a before and after.
- **The rig, drawn.** Your Mac with its real ports, and each drive hung
  off the port it is on: Thunderbolt enclosures, daisy chains, docks and
  USB hubs, including a hub with nothing plugged into it. Drag a drive to
  the right port if the drawing has it wrong and the app remembers. Macs
  from M1 on are in the port database.
- **Roles and media types.** Mark each drive as card, RAID or shuttle,
  and say what it is: CFexpress, SD, CFast, XQD/SxS, RED MINI-MAG, Codex,
  SSD mag, NVMe, SATA SSD or hard drive. The type sets the speed the app
  expects before anything is tested.
- **Speed tests.** Each drive alone, then card to shuttles, card to RAID,
  card to everything, RAID to shuttles, and every destination writing at
  once. Cards are only read. Test files are deleted afterwards.
- **Where to plug things.** Suggestions weigh a free Mac port, a spare
  port on a Thunderbolt enclosure, or a hub, each costed with the cable
  it shares. Move the drives, rescan, test again, and the two runs are
  shown side by side.
- **Port fit by media type.** For each drive: what its media needs, what
  its connection gives it, and whether that is a good fit, held back,
  sharing, or slow enough to share.
- **Dropped connections.** A drive that macOS keeps resetting is flagged
  from the system log, and speed tests refuse to write to it.
- **Silverstack rundown.** Multi-destination or Cascading Copy, 1st and
  2nd Run, checksum method, verification, ASC MHL, minutes per card and
  cabling. Copy it or export it as Markdown.
- **Demo rig.** A pretend cart to try the app on with nothing plugged in.
- **Check for Updates.** Asks the releases page whether there is a newer
  version, on its own every couple of days only if you say yes. It never
  installs anything itself.
- **Buy Me a Beer.** A code to point a phone at, in Help › Buy Me a Beer.
  Deliberately not a link: the app doesn't send anybody to a payment page.
