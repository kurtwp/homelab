<p align="center">
  <a href="https://youtu.be/Jej3GBkAPfc"><img src="img/thumbnail.jpg" width="720" alt="Watch on YouTube: Start a Home Lab. No rack. No problem."></a>
</p>

<p align="center">
  <a href="https://youtu.be/Jej3GBkAPfc"><img src="https://img.shields.io/badge/%E2%96%B6%20watch%20on-YouTube-E62117?style=for-the-badge" alt="Watch on YouTube"></a>
  <a href="https://pasewaldt.com"><img src="https://img.shields.io/badge/free%20guides-pasewaldt.com-E3B341?style=for-the-badge" alt="Free guides at pasewaldt.com"></a>
  <img src="https://img.shields.io/badge/runtime-4%20min-555?style=for-the-badge" alt="Runtime: about 4 minutes">
  <img src="https://img.shields.io/badge/level-beginner-3FB950?style=for-the-badge" alt="Level: beginner">
</p>

# Start a Home Lab: No Rack, No Expensive Hardware, No Problem

**[▶ Watch the video on YouTube](https://youtu.be/Jej3GBkAPfc)** · about 4 minutes · for anyone who likes to tinker, at any age

A home lab is simply a place to learn by doing: a few computers and some network gear at home that you can set up, break, fix and tinker with. You don't need to be an expert. You don't need a rack. You don't need expensive hardware. Some of my gear sits on a plain wall shelf, and some of it lives in an ordinary TV cabinet. **One spare computer is enough to begin.**

## 🎞️ Chapters

Click a time to jump straight to that part of the video.

| Time | Chapter | In one line |
|---|---|---|
| [0:00](https://youtu.be/Jej3GBkAPfc?t=0) | Welcome | Who I am and what this tour covers. |
| [0:13](https://youtu.be/Jej3GBkAPfc?t=13) | What is a home lab? | A place to set up, break and fix things, and learn by doing. |
| [0:27](https://youtu.be/Jej3GBkAPfc?t=27) | You can just start | No rack, no expensive hardware. A shelf and a cabinet will do. |
| [0:42](https://youtu.be/Jej3GBkAPfc?t=42) | What's in my lab | Network gear, storage, a mini PC cluster and my desktop. |
| [1:07](https://youtu.be/Jej3GBkAPfc?t=67) | KVM switch and AI server | Remote control from my desk, and my newest project. |
| [1:37](https://youtu.be/Jej3GBkAPfc?t=97) | What it cost | Three mini PCs for about $149 each, sipping power 24/7. |
| [2:01](https://youtu.be/Jej3GBkAPfc?t=121) | First project: backups | A nightly backup at 3 AM, so a dead computer isn't a disaster. |
| [2:24](https://youtu.be/Jej3GBkAPfc?t=144) | Home Lab Manager | The free app I built to keep track of everything. |
| [2:46](https://youtu.be/Jej3GBkAPfc?t=166) | Free guides and tools | Step-by-step guides and about 100 study PDFs, no account needed. |
| [3:22](https://youtu.be/Jej3GBkAPfc?t=202) | Three easy steps | How to start this weekend with what you already have. |
| [4:06](https://youtu.be/Jej3GBkAPfc?t=246) | Tell me what you'd like to learn | Your turn, in the comments. |

## 🏠 No rack required

<table>
  <tr>
    <td width="50%" valign="top"><img src="img/wall-shelf.jpg" alt="A plain white wall shelf holding a UniFi gateway, a switch and a NAS, with network cables running down the wall."><br><b>A plain wall shelf.</b> The network gear and storage live up here.</td>
    <td width="50%" valign="top"><img src="img/cabinet.jpg" alt="An ordinary dark wood TV cabinet with glass doors holding network gear and computers, with a desk phone and NAS units on top."><br><b>An ordinary TV cabinet.</b> I used to have a TV on top of it.</td>
  </tr>
</table>

## 🧰 What's in my lab

You don't need any of this to start. It's what *my* lab grew into, one piece at a time.

| Part | What I use | What it does |
|---|---|---|
| 🌐 Network | Ubiquiti UniFi | Firewall, switches and Wi-Fi. |
| 💾 Storage | Synology NAS units, plus a Ubiquiti UNAS 2 | Files and backups. |
| 🧱 Cluster | Three mini PCs | A small k3s (Kubernetes) cluster. [Read the build](../kubernetes) |
| 🖥️ Desktop | Ubuntu Desktop 26.04 | My everyday computer. |
| 🗄️ Server | Ubuntu Linux | Runs my apps and scripts, like Home Lab Manager. |
| 🎛️ KVM switch | A small silver KVM-over-IP box | Lets me control another computer from my own desk. |
| 🤖 AI server | Minisforum MS-A2 mini PC with an NVIDIA RTX PRO 4000 Blackwell card | Runs AI models at home. [Watch part one](https://youtu.be/iP7V5ckdDJI) · [Ollama commands](../Ollama) |

<table>
  <tr>
    <td width="33%" valign="top"><img src="img/mini-pc-cluster.jpg" alt="Three small grey mini PCs stacked on a desk."><br><b>The cluster.</b> Three mini PCs, about $149 each.</td>
    <td width="33%" valign="top"><img src="img/kvm-switch.jpg" alt="A small silver KVM box on a desk with cables plugged in."><br><b>The KVM switch.</b> Remote control from my desk.</td>
    <td width="33%" valign="top"><img src="img/ai-server.jpg" alt="A black mini PC next to a graphics card in an open frame, both powered on."><br><b>The AI server.</b> My newest project.</td>
  </tr>
</table>

## 💵 It doesn't have to be expensive

- **Start with what you have.** An old laptop or a "junk" PC is a perfectly good first server. Put Linux on it and you're on your way.
- **Mini PCs are the sweet spot.** I bought three for my cluster at about **$149 each** (prices change, so shop around).
- **They're cheap to run, too.** Mini PCs use much less power than a regular desktop, which matters when something runs 24 hours a day, 7 days a week.

## 🚀 Three easy steps to start

1. **Find a spare computer.** A laptop, an old PC, or even the computer you have now. Install Linux on it.
2. **Pick one small project.** Backing up your photos or your main computer is a great first one. Here's [my backup guide](../ubuntu_synology_rsync).
3. **Write down what you did.** So you can do it again. And don't be shy about sharing it, in a video, a blog or a GitHub page. Explaining it is how it sticks.

> [!TIP]
> **Your first project: backups.** Every night at 3 AM my computers copy themselves to my NAS with rsync. If a computer dies, a backup is already waiting. It's one of the easiest and most useful things a home lab can do. [Follow my guide](../ubuntu_synology_rsync).

## 🗂️ Keep track as it grows

As your lab grows, it gets easy to lose track of what's in it. So I built a free app, **[Home Lab Manager](https://github.com/kurtwp/HomeLabManager)**. It finds the devices on your network, keeps a list of them, and can alert you by Discord or email when one goes offline.

## 📚 Everything from the video

All free. No account needed.

- 🌐 **My website, with guides and tools:** [pasewaldt.com](https://pasewaldt.com)
- 🤖 **Part one, my AI server build:** [watch on YouTube](https://youtu.be/iP7V5ckdDJI)
- 🗂️ **Home Lab Manager (free app):** [github.com/kurtwp/HomeLabManager](https://github.com/kurtwp/HomeLabManager)
- 💾 **Back up Ubuntu to a Synology NAS:** [step-by-step guide](../ubuntu_synology_rsync)
- 🧱 **Kubernetes on mini PCs:** [build notes](../kubernetes)
- 🔌 **How my home network grew:** [with diagrams](../homeNetwork)
- 📖 **About 100 free study PDFs** (Cisco, Juniper, Wireshark, Linux and more): [the library](../../docs)

## ❓ Questions people ask

**Do I need a server rack?** No. Mine is a wall shelf and a TV cabinet.

**What's the cheapest way in?** A computer you already own. Install Linux and pick one small project.

**Am I too old to start?** Never. It's never too late to start tinkering.

**What should I learn first?** Backups. They're easy, and useful the very first night.

💬 **What would you like to learn next?** Tell me in the [comments on the video](https://youtu.be/Jej3GBkAPfc).

---

[⬅ Back to the home lab](../../) · [My website](https://pasewaldt.com) · [Prompts from my AI videos](https://github.com/kurtwp/claude-videos) · [Subscribe on YouTube](https://www.youtube.com/@kurtpasewaldt?sub_confirmation=1)
