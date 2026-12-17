% I Love to copyparty
% Kamikaze Joe <[kamikazejoe@gmail.com]>
%![](static/qrcode.png)<br/>Talk: [${TALK_URL}](${TALK_URL})<br/>Repo: [${REPO_URL}](${REPO_URL})

# The Swap Meet

## Hello, World

- For fifty years, sharing files has been how hackers said "hello"


::: notes
- Walk up holding a floppy or a USB stick. Don't say anything for a beat.
- Ask for hands: who got their first distro, tool, zine, game or warez from someone handing them a disk at a meetup, LAN party or con?
- Pause and let the hands go up. The whole room is in on the premise before slide two.
- Thesis, said out loud: Sharing information isn't a side effect of hacker culture, it **is** hacker culture. This talk is about the newest disk.
:::

# Sharing Is the Culture

## The Hacker Ethic

> "All information should be free."

- Steven Levy, *Hackers* (1984)
- Not a slogan: it's how we actually learn
- Defense gets better because offense publishes

::: notes
- Levy wrote down the ethic he saw at MIT's Tech Model Railroad Club and the early hacker scene: access to computers should be unlimited, all information should be free, mistrust authority, promote decentralization.
- Make it personal: Everything I know in security came from someone who chose to share it. Be it a Blog Post, Writeups, PoCs, talks, CTF solutions, a tool someone dropped on GitHub.
- It's the very reason, at least I hope it is, that we are all here tonight.
:::

## The First Fight Was About Sharing

- **1975:** Altair BASIC on paper tape, copied and passed around at Homebrew
- **1976:** Gates' *Open Letter to Hobbyists*
- Sharing vs. owning: the argument never ended

::: notes
- Homebrew Computer Club, Menlo Park. 
  - A paper tape of Micro-Soft's Altair BASIC got out, 
  - members duplicated it and handed copies around at meetings.
- Gates' "Open Letter to Hobbyists" (Feb 1976) 
  - called that theft. 
  - The hobbyists' answer, in part, was Tiny BASIC: 
  - a free implementation, published openly. "Copyleft" even shows up in Tiny BASIC's history.
- Point to land: from day one, the scene's response to "you can't share this" was "fine, we'll build one we can share."
- Keep it short. This is context, not a history lecture.
:::

## The Medium Changes

| Era | The disk |
|---|---|
| '70s | Paper tape |
| '80s | Floppies, BBSes, mail-trading |
| '90s | Demoscene disks, zines, con CD-Rs |
| '00s | USB sticks |
| '10s | File Sharing sites, Bittorrent |
| Now | ? |

::: notes
- Run down the table fast. Each row is a way people physically handed knowledge to each other.
- BBSes: dial up, download, upload to keep your ratio. Demoscene: swappers mailing disks worldwide with a letter and a stamp, often reused.
- Con CD-Rs and USB sticks: everyone who went to cons in the 2000s has a drawer of these.
- Leave the last row as a question mark. That's the rest of the talk.
- The medium changes, the handshake doesn't.
:::

# Walls and Lunchboxes

## Getting Creative

- As file sharing was cracked down on, we had to get creative with sharing
- Sites seized, clients sued, torrents throttled
- So we took it offline

::: notes
- The '10s row on the last slide didn't happen in a vacuum. Through the 2000s, every open way of sharing online got hit.
- Rapid-fire timeline, pick two or three:
  - **2001:** Napster shut down by court order.
  - **2006:** Swedish police raid The Pirate Bay's servers.
  - **2007:** Comcast caught secretly throttling BitTorrent; the FCC ordered it to stop in 2008.
  - **2010:** LimeWire shut down by injunction.
  - **2012:** Megaupload seized by the FBI, one day after the SOPA/PIPA blackout protests.
  - **2013:** ISPs start sending "six strikes" copyright alert letters.

- The internet went from the place you shared to the place you got caught sharing.
- So people did what hackers always do: routed around the damage. If the network is watched, don't use the network.
- Dead Drops and the PirateBox were both explicitly about sharing that is offline, local and anonymous.
:::

## Dead Drops & PirateBox

- **2010, Dead Drops:** USB sticks cemented into walls
- **2011, PirateBox:** an offline Wi-Fi file server in a lunchbox
- Plans copylefted and given away

::: notes
**Dead Drops**

- Aram Bartholl, Berlin, 2010. USB sticks mortared into walls, with only the plug sticking out. Plug your laptop into a building, take files, leave files. Anonymous, offline, public.

**PirateBox**

- David Darts, chair of NYU's art department, 2011. He wanted to share big files with his students easily and found nothing on the market.
- Built an offline Wi-Fi network plus file server and put it in his daughter's black lunchbox with a Jolly Roger on the lid. Anyone in range could connect, chat anonymously, upload and download. No internet connection, on purpose.
- Inspired by Dead Drops, pirate radio and free culture. He published the build instructions and copylefted them. Later versions ran on a cheap TP-Link MR3020 travel router, then Raspberry Pi.
- Spinoffs: LibraryBox, a download-only version for libraries.
- People did fun things: cross-country trips collecting uploads from strangers, like a digital scrapbook.
:::

## The Lunchbox Sank

- **2019:** PirateBox shuts down
- Locked router firmware, browsers forcing HTTPS
- Sharing moved into walled gardens

::: notes
- It was fun while it lasted.
- Nov 17, 2019: Matthias Strubel, the project lead, announced the end. His reasons: more routers shipping with locked firmware, and browsers pushing HTTPS everywhere, which broke the captive-portal model.
- Meanwhile, sharing moved into products: AirDrop (Apple only), Nearby Share, cloud links that need accounts. Convenient, but someone else owns the pipe.
- I personally really loved the Pirate Box.  I've been looking for a replacement ever since.
:::

# copyparty

## The New Disk

- Turn almost any device into a file server
- Any browser is the client: no app, no account
- One person's project, MIT licensed, given away

::: notes
- github.com/9001/copyparty, by ed (9001). First commit May 26, 2019. MIT license.
- The pitch from the README: turn almost any device into a file server with resumable uploads and downloads, using any web browser.
- Hardware is not just restricted to routers.
- It'll run on anything that runs python.  Single board computers, a small NUC like this one. Even some Android devices
- And it's exactly the ethic we just talked about: one person built a tool for their own problem and gave it to everyone.
:::

## Live: The Disk Swap

- SSID: "DC314_D34Ddr0p"
- <https://copy.party>
- Drop a file, take a file

::: notes
**DEMO. Have it running before you walk up; just switch windows.**

:::

## Why It's Great

- **Runs on anything:** Python 2 or 3, single file, no required deps
- Every File Transfer Protocol
- **Dead-drop mode:** write-only folders
- **A disk you get back:** uploads that self-destruct

::: notes
**Portable like a USB stick**

- The server needs only Python 2 or 3. Every dependency is optional and adds bonus features (thumbnails, transcoding).
- `copyparty-sfx.py` is a single self-contained file. There's also `copyparty.exe` for Windows, and packages for Arch, Homebrew, Nix, Gentoo, and an Android app.
- Runs fine on a Raspberry Pi or a phone, so it's the spiritual successor to the PirateBox lunchbox.
- Support's every protocol
- One of its stated goals: be a good emergency solution for moving files between ancient boxes. Every browser should at least be able to browse, download and upload.
- The project philosophy is "inverse Linux philosophy": do all the things and do an okay job.

**Feature blitz, if anyone asks**

- Protocols: HTTP, WebDAV, FTP, TFTP, SMB, SFTP.
- Resumable, deduplicated uploads; "unpost" to undo an accidental upload.
- Per-folder, per-user permissions. Write-only folders work like a dead drop.
- Uploads can be given a lifetime, so they delete themselves.
- Media indexer, thumbnails, audio transcoding. It's secretly a music server too.
- Event hooks run a program on upload, rename and so on.
- Zeroconf announces it on the LAN.
:::

## Party Responsibly

```bash
copyparty --qr \
  -v ./share:share:r \
  -v ./drop:drop:w
```

- Run bare, **everyone gets read/write** to the current folder
- Sharing is caring; sharing your home directory is not

::: notes
- With no arguments (or double-clicking it on Windows), copyparty shares the current folder read/write with everyone. Great for an emergency, bad at a hacker con.
- Volume syntax is `-v SRC:URL:PERMS`. `r` is read for everyone, `w` is write-only for everyone. Add accounts with `-a user:pass` and give permissions per user.
- **Check this against the current README before presenting.** The flags may have changed between versions.
- The README is honest too: it calls its SMB server unsafe, slow and not recommended over WAN. Good docs deserve a shout-out.
- Lesson for the room: convenience is the attack surface. That's true of every sharing tool, back to the floppy with a boot-sector virus on it.
:::

# Be the Person With the Disk

## Your Turn

- Next meetup or con, **bring something to share**
- Your slides, your tools, your notes
- That one PDF that taught you something

::: notes
- Callback to the opener: somebody handed you a disk once. Be that person.
- Concrete ask: next STL2600 meeting or con, bring a Pi or a laptop running copyparty. Fill it with your slides, your tools, a reading list, the PDF that got you into this.
- Make the drop folder write-only so people can leave things for each other without browsing.
- End line: "The medium changed. The handshake didn't. Throw a party."
:::

# The End

---

[Your Name] <[you@example.com]>

![](static/qrcode.png)

Talk: [${TALK_URL}](${TALK_URL})

Repo: [${REPO_URL}](${REPO_URL})

copyparty: [github.com/9001/copyparty](https://github.com/9001/copyparty)
