<!-- SECOURSES:START -->
<div align="center">

# runpodctl: Fast File Transfer Between Your PC and RunPod

**The RunPod command line tool sends files between your computer and a pod and controls your pods. A SECourses batch file installs it on Windows and adds it to the PATH.**

<a href="https://www.patreon.com/posts/87505171"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="RunPodCTL 1-Click Installer BAT for Fast RunPod File Transfers"></a>
<a href="https://furkangozukara.com/apps/runpodctl-1-click-installer-bat-for-fast-runpod-file-transfers/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=QN1vdGhjcRc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[RunPodCTL 1-Click Installer BAT for Fast RunPod File Transfers](https://www.patreon.com/posts/87505171)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [runpod/runpodctl](https://github.com/runpod/runpodctl)

runpodctl is the official RunPod tool for working with GPU pods from a terminal. You can start and stop pods and move models, datasets and results between a pod and your PC, or between two pods.

This copy is from February 2023 and holds the chapter list of our RunPod tutorial, which the RunPod team also accepted into the original project. The SECourses installer downloads version 1.9.0 from the official releases.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=QN1vdGhjcRc"><img src="https://img.youtube.com/vi/QN1vdGhjcRc/maxresdefault.jpg" width="100%" alt="Don&#x27;t Hit Terminate! Run Stable Diffusion on RunPod Without Losing Your Files (2023 Full Guide)"></a><br><a href="https://www.youtube.com/watch?v=QN1vdGhjcRc"><b>Don&#x27;t Hit Terminate! Run Stable Diffusion on RunPod Without Losing Your Files (2023 Full Guide)</b></a><br><a href="https://furkangozukara.com/videos/ultimate-runpod-tutorial-for-stable-diffusion-automatic1111-data/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=bBxgtVD3ek4"><img src="https://img.youtube.com/vi/bBxgtVD3ek4/maxresdefault.jpg" width="100%" alt="Run ComfyUI and SwarmUI on Cloud GPUs: Full RunPod &amp; Massed Compute Setup Tutorial"></a><br><a href="https://www.youtube.com/watch?v=bBxgtVD3ek4"><b>Run ComfyUI and SwarmUI on Cloud GPUs: Full RunPod &amp; Massed Compute Setup Tutorial</b></a><br><a href="https://furkangozukara.com/videos/no-powerful-gpu-run-comfyui-and-swarmui-on-cloud-gpus-runpod-massed/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [RunPodCTL 1-Click Installer BAT for Fast RunPod File Transfers](https://furkangozukara.com/apps/runpodctl-1-click-installer-bat-for-fast-runpod-file-transfers/): RunPodCTL installer .bat file script that downloads runpodctl.exe to your C drive and adds it to your PATH for super fast file transfers between PC and pods.
- [RunPod to Google Drive: Quickly Upload Files With runpodctl & Colab](https://furkangozukara.com/apps/runpod-to-google-drive-quickly-upload-files-with-runpodctl-colab/): RunPod files can be uploaded to Google Drive quickly with runpodctl and a Google Colab notebook, and every step is explained inside the notebook linked here.
- [RunPod Cloud GPU Tutorials for AI: ComfyUI, SwarmUI, Training & More](https://furkangozukara.com/playlists/runpod-tutorials/): No powerful GPU? These tutorials run ComfyUI, SwarmUI, LoRA and model training, voice cloning, lip sync and other generative AI apps on RunPod cloud GPUs.
- [Cloud GPU Guides: RunPod, Massed Compute, SimplePod, Kaggle](https://furkangozukara.com/topics/cloud-gpu/): Run every app on cloud GPUs: RunPod, Massed Compute (with the SECourses coupon), SimplePod and free Kaggle notebooks, with step-by-step guides.
- [RunPod vs Massed Compute vs SimplePod for AI Compared](https://furkangozukara.com/guides/runpod-vs-massed-compute-vs-simplepod/): RunPod vs Massed Compute vs SimplePod for AI compared on hourly GPU prices, storage, disk speed and reliability, and how 1-click AI installers run on each.

## 🧩 Related SECourses apps and posts

- **[ComfyUI & SwarmUI on Massed Compute and RunPod: Cloud GPU Tutorial](https://www.patreon.com/posts/141537068)**: ComfyUI and SwarmUI set up in 1 click on Massed Compute and RunPod cloud GPUs, with multi-GPU backends for faster Qwen, FLUX and Wan 2.2 generation. ([guide](https://furkangozukara.com/apps/comfyui-swarmui-on-massed-compute-and-runpod-cloud-gpu-tutorial/))
- **[Hugging Face Upload & Download Notebook: Private Repos & Multi Commit](https://www.patreon.com/posts/104672510)**: Hugging Face notebook that uploads and downloads models and files fast, with private repositories and multi commit support; V23 handles more token cases. ([guide](https://furkangozukara.com/apps/hugging-face-upload-download-notebook-private-repos-multi-commit/))
- **[RunPod to Google Drive: Quickly Upload Files With runpodctl & Colab](https://www.patreon.com/posts/80924234)**: RunPod files can be uploaded to Google Drive quickly with runpodctl and a Google Colab notebook, and every step is explained inside the notebook linked here. ([guide](https://furkangozukara.com/apps/runpod-to-google-drive-quickly-upload-files-with-runpodctl-colab/))

## ❓ Questions and answers

**How do I install runpodctl on Windows?**

Download `runpodctl_installer.bat` from the [Patreon post](https://www.patreon.com/posts/87505171) and double click it. It puts the program on your C drive and adds it to the PATH.

**How do I copy a file from RunPod to my PC?**

Run `runpodctl send` with the file name in the pod terminal, then paste the `runpodctl receive` command it prints into a terminal on your PC.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# runpodctl
runpodctl is a CLI tool to automate / manage GPU pods for [runpod.io](https://runpod.io).

**Please note that there is a breaking change in 1.8.0 that is incompatible with previous versions. You can check your version by typing**
```
runpodctl version
```

All pods automatically come with runpodctl installed with a pod-scoped API key!

## Tutorial
A very detailed tutorial that shows how to utilize runpodctl in multiple situations: https://www.youtube.com/watch?v=QN1vdGhjcRc

runpodctl chapters: 

[How to install runpodctl latest version to transfer files very quickly between Pods and PC](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=1384s)

[How to upload thousands of images (big data) from your computer to RunPod via runpodctl](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=2068s)

[How to send files from your PC to RunPod via runpodctl](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=2106s)

[How to download a folder from RunPod to your PC via runpodctl very quickly](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=2549s)

[How to add runpodctl to environment path to use from every folder](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=2589s)

[How to download your trained model files (ckpt) into your PC very fast via runpodctl](https://www.youtube.com/watch?v=QN1vdGhjcRc&t=4871s)


## install linux/osx command line
get latest binary from [releases](https://github.com/Run-Pod/runpodctl/releases)

linux
```
wget --quiet --show-progress https://github.com/Run-Pod/runpodctl/releases/download/v1.9.0/runpodctl-linux-amd -O runpodctl && chmod +x runpodctl && sudo cp runpodctl /usr/bin/runpodctl
```

osx (ARM)
```
wget --quiet --show-progress https://github.com/runpod/runpodctl/releases/download/v1.9.0/runpodctl-darwin-arm -O runpodctl && chmod +x runpodctl && sudo mv runpodctl /usr/local/bin/runpodctl
```

![](https://github.com/runpod/runpodctl/blob/main/runpodctllinux.gif)

## how to transfer data
Using send or receive command does not require API keys due to built-in security of one-time codes.

Run the following on the computer that has the file you want to send
```
runpodctl send data.txt
```

The command should output something like
```
Sending 'data.txt' (5 B)
Code is: 8338-galileo-collect-fidel
On the other computer run

runpodctl receive 8338-galileo-collect-fidel
```

Run the following on the computer that you want to send the file to
```
runpodctl receive 8338-galileo-collect-fidel
```

It should start transferring with output that looks like
```
Receiving 'data.txt' (5 B)

Receiving (<-149.36.0.243:8692)
data.txt 100% |████████████████████| ( 5/ 5B, 0.040 kB/s)
```

<br />

## download with windows powershell

```
wget https://github.com/runpod/runpodctl/releases/download/v1.9.0/runpodctl-win-amd -O runpodctl.exe
```

![](https://github.com/runpod/runpodctl/blob/main/runpodctlwindows.gif)

<br />

## how to transfer data
Using send or receive command does not require API keys due to built-in security of one-time codes.

Run the following on the computer that has the file you want to send
```
./runpodctl.exe send data.txt
```

The command should output something like
```
Sending 'data.txt' (5 B)
Code is: 8338-galileo-collect-fidel
On the other computer run

runpodctl receive 8338-galileo-collect-fidel
```

Run the following on the computer that you want to send the file to
```
runpodctl receive 8338-galileo-collect-fidel
```

It should start transferring with output that looks like
```
Receiving 'data.txt' (5 B)

Receiving (<-149.36.0.243:8692)
data.txt 100% |████████████████████| ( 5/ 5B, 0.040 kB/s)
```

<br />

# Using google drive

You can use the following links for google colab

[Send](https://colab.research.google.com/drive/1UaODD9iGswnKF7SZfsvwHDGWWwLziOsr#scrollTo=2nlcIAY3gGLt)

[Receive](https://colab.research.google.com/drive/1ot8pODgystx1D6_zvsALDSvjACBF1cj6#scrollTo=RF1bMqhBOpSZ)

# how to manage pods
Visit [docs](doc/runpodctl.md) for details of all commands.

First configure the API key. You can get API key from [runpod](https://runpod.io/client/settings).
```
runpodctl config --apiKey={key}
```
Get all pods:
```
runpodctl get pod
```
Get a pod:
```
runpodctl get pod {podId}
```
Start an ondemand pod.
```
runpodctl start pod {podId}
```
Start a spot pod with bid. The bid price you set is the price you will pay if not outbid:
```
runpodctl start pod {podId} --bid=0.3
```
Stop a pod:
```
runpodctl stop pod {podId}
```

<br />
<br />

# thanks to
- [cobra](https://github.com/spf13/cobra)
- [croc](https://github.com/schollz/croc)
- [golang](https://go.dev/)
- [nebula](https://github.com/slackhq/nebula)
- [viper](https://github.com/spf13/viper)
