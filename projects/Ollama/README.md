<p align="center">
  <a href="https://youtu.be/QPEIgzsIxVw"><img src="https://i.ytimg.com/vi/QPEIgzsIxVw/maxresdefault.jpg" width="720" alt="Watch on YouTube: Ubuntu Ran Local AI Up to 30% Faster, Except Once"></a>
</p>

<p align="center">
  <a href="https://youtu.be/QPEIgzsIxVw"><img src="https://img.shields.io/badge/%E2%96%B6%20watch%20part%202-YouTube-E62117?style=for-the-badge" alt="Watch Part 2 on YouTube"></a>
  <a href="https://youtu.be/iP7V5ckdDJI"><img src="https://img.shields.io/badge/%E2%96%B6%20watch%20part%201-YouTube-E62117?style=for-the-badge" alt="Watch Part 1 on YouTube"></a>
  <img src="https://img.shields.io/badge/runtime-21%20min-555?style=for-the-badge" alt="Runtime: about 21 minutes">
</p>

# Running AI Models with Ollama: Windows 11 vs Ubuntu

Same mini PC, same 24 GB graphics card, same three tests. In **[Part 1](https://youtu.be/iP7V5ckdDJI)** I built the machine and ran Ollama on Windows 11. In **[Part 2](https://youtu.be/QPEIgzsIxVw)** I wiped it, installed Ubuntu Server 26.04 and ran the tests again. **Ubuntu won two out of three, by up to 30%.**

This page has the results and every step from Part 2. Just want the Ollama commands? They're in the [cheat sheet](commands.md).

## 📊 The results

![Bar chart of Ollama speed on Windows 11 and Ubuntu 26.04. Ubuntu is 10.2% slower on llama3.1, 22.0% faster on qwen3.5 and 30.4% faster on command-r-plus.](img/results-windows-vs-ubuntu.png)

Tokens per second (Ollama's "eval rate"). Higher is better.

| Model | Download | Fits in 24 GB? | Windows 11 | Ubuntu 26.04 | Ubuntu is |
|---|---|---|---|---|---|
| llama3.1 | 4.9 GB | Yes | **128.82** | 115.63 | 10.2% slower |
| qwen3.5 (a thinking model) | 6.6 GB | Yes | 74.65 | **91.09** | 22.0% faster |
| command-r-plus | 59 GB | No, 66% CPU / 34% GPU | 1.12 | **1.46** | 30.4% faster |

- **The big model gained the most.** My best guess is that Windows was already using some of the card's memory, so less of the model fit on the GPU. On Ubuntu Server the card sat almost empty, using 2 MiB before Ollama was installed.
- **Windows won llama3.1,** and I don't know why. You can't win everything.
- **This is a simple test, not a lab benchmark.** Speeds move a little from run to run, so the live runs in the video differ slightly from the chart.

## 🧰 The hardware

| Part | What I use |
|---|---|
| Mini PC | Minisforum MS-A2, Ryzen 9 9955HX, 96 GB RAM, 2 TB SSD |
| Graphics card | PNY NVIDIA RTX PRO 4000 Blackwell, 24 GB |
| Dock | Minisforum DEG1, connected by OCuLink |
| Power supply for the dock | 750 W |

[Part 1](https://youtu.be/iP7V5ckdDJI) shows how all the parts go together.

## 🎞️ Chapters

Click a time to jump straight to that part of Part 2.

| Time | Chapter | In one line |
|---|---|---|
| [0:00](https://youtu.be/QPEIgzsIxVw?t=0) | What we are testing | The same three tests as Part 1, now on Ubuntu. |
| [1:22](https://youtu.be/QPEIgzsIxVw?t=82) | Install Ubuntu Server 26.04 | Static IP address, whole disk, OpenSSH server. |
| [6:35](https://youtu.be/QPEIgzsIxVw?t=395) | Update and NVIDIA driver | Patch the server, install the driver, check the card. |
| [9:37](https://youtu.be/QPEIgzsIxVw?t=577) | Install Ollama | One command, and it finds the GPU. |
| [10:30](https://youtu.be/QPEIgzsIxVw?t=630) | Download the models | llama3.1, qwen3.5 and the 59 GB command-r-plus. |
| [12:10](https://youtu.be/QPEIgzsIxVw?t=730) | The speed test | Running the models with `--verbose` to see tokens per second. |
| [14:58](https://youtu.be/QPEIgzsIxVw?t=898) | A 59 GB model on a 24 GB GPU | What happens when a model doesn't fit. |
| [15:41](https://youtu.be/QPEIgzsIxVw?t=941) | Results: Windows vs Ubuntu | Side by side, all three models. |
| [17:22](https://youtu.be/QPEIgzsIxVw?t=1042) | Page Assist in Chrome | A chat window for Ollama, from another PC. |
| [18:51](https://youtu.be/QPEIgzsIxVw?t=1131) | Set up Ollama for other PCs | The two settings that open it to your network. |
| [20:04](https://youtu.be/QPEIgzsIxVw?t=1204) | What is next | A second GPU. |

## 🚀 Do it yourself

### 1. Install Ubuntu Server 26.04

Boot from the installer USB. Below are the choices I made:

- **Ubuntu Server**, the full version, not minimized
- A **static IP address**, so the server is always in the same place
- **Use an entire disk**, with LVM turned off. This erases everything on that disk.
- **Install OpenSSH server**, so you can log in from another computer

### 2. Update the server

```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

### 3. Install the NVIDIA driver

```bash
sudo ubuntu-drivers list      # see which drivers are available
sudo ubuntu-drivers install   # install the recommended one
sudo reboot
```

Check that Ubuntu sees the card:

```bash
nvidia-smi
nvidia-smi -q | grep -A3 "Link"   # PCIe speed and width
```

My card shows a link width of 4x instead of 16x. That's normal here, because OCuLink has four lanes. You don't need to install CUDA separately, because Ollama brings its own.

### 4. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Look for **NVIDIA GPU installed** at the end. If `curl` is missing, run `sudo apt install curl` first.

### 5. Download the models

```bash
ollama pull llama3.1
ollama pull qwen3.5
ollama pull command-r-plus    # 59 GB, so this one takes a while
ollama list
```

### 6. Run the speed test

`--verbose` prints the timing after each answer. The number to compare is **eval rate**. Stop each model before you start the next, so each one gets the whole card.

```bash
ollama run llama3.1 --verbose "Write a 50 word story."
ollama stop llama3.1

ollama run qwen3.5 --verbose "Write a 50 word story."
ollama stop qwen3.5

ollama run command-r-plus --verbose "Write a 25 word story."
```

While a model is loaded, `ollama ps` shows how much of it is on the GPU and how much spilled over to the CPU and regular RAM.

### 7. Use it from another PC

Out of the box, Ollama only answers on the server itself. To open it to your network:

```bash
sudo systemctl edit ollama
```

Add these lines in the space near the top, then save:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_ORIGINS=*"
```

Restart Ollama:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

On your other PC, install the **Page Assist** extension in Chrome and set its Ollama URL to `http://YOUR-SERVER-IP:11434`. Pick a model and start chatting.

> [!WARNING]
> Ollama has no password. With these settings, anyone on your network can use it. Only do this on a network you trust, and never forward port 11434 to the internet.

## 🔭 What's next

I'm adding a second GPU. More of the big model should fit on the cards, so I want to see how much faster it gets.

💬 **Which model should I test next?** Tell me in the [comments on the video](https://youtu.be/QPEIgzsIxVw).

---

[⬅ Back to the home lab](../../) · [Ollama commands](commands.md) · [My website](https://pasewaldt.com) · [Prompts from my AI videos](https://github.com/kurtwp/claude-videos) · [Subscribe on YouTube](https://www.youtube.com/@kurtpasewaldt?sub_confirmation=1)
