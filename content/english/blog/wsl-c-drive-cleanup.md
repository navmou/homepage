---
title: "Why Deleting Files in WSL Doesn’t Free Space on C: — and How to Reclaim It"
meta_title: "Why Deleting Files in WSL Doesn’t Free Space on C: — and How to Reclaim It"
description: "Why Deleting Files in WSL Doesn’t Free Space on C: — and How to Reclaim It."
date: 2026-05-27T00:00:00+01:00
author: "Navid Mousavi"
tags: ["Windows", "Programming", "WSL", "Linux", "Virtual Environment", "Docker"]
draft: false
---


If you use WSL2 heavily for development, chances are you have hit this confusing moment at least once: you delete tens of gigabytes inside Ubuntu, check Windows Explorer, and discover that **your C: drive is still just as full as before**.
It feels wrong, but it’s expected!

The reason is that WSL2 stores each Linux distribution in a **virtual hard disk** (`ext4.vhdx`) on the Windows side. That disk grows dynamically as you use it, but it does **not automatically shrink when you delete files inside Linux**.

I had always used Linux as a standalone installation, so I had never run into this problem before. That changed when I wasn't allowed to install Linux as the only operating system on my company computer and had to use WSL instead. I wrote this article mostly for myself, so I would remember how to deal with annoying WSL. It explains what is really happening, how to safely reclaim the lost space, and what you can do to keep WSL from quietly bloating your C: drive over time.



#### The Mental Model: WSL2 Uses a Virtual Disk, Not Native Windows Files

WSL2 is not just “Linux files sitting directly on Windows.” Each WSL2 distribution is stored in a **Virtual Hard Disk (VHD)** using the ext4 file system, represented on Windows as an `ext4.vhdx` file. That file typically lives somewhere under your user profile unless you installed or imported the distro elsewhere.

That design has an important consequence:

- adding data inside WSL causes the VHDX to **expand** as needed, up to its configured maximum size
- deleting data inside WSL frees space **inside the Linux filesystem**, but does **not automatically reduce the physical size** of the `.vhdx` file on Windows

So even if Ubuntu says you now have lots of free space, Windows may still show the same disk usage on C: because the backing VHDX file has not been compacted yet.


#### Why `df -h` Can Be Misleading

A lot of users first notice the problem when they run something like:
```powershell
wsl --system -d Ubuntu-22.04 df -h /mnt/wslg/distro
```
A result like:
```text
/dev/sdc 1007G 235G 722G 25%
```
can look alarming, but it usually does **not** mean WSL is consuming 1007 GB on your C: drive.

In most cases, it means the virtual disk has a **maximum capacity** of around 1 TB, while only part of that space is actively used inside Linux. The real question is ***How large is the `ext4.vhdx` file on Windows right now?***
That is the number that matters when your C: drive is running out of space.


#### The Fix: Reclaiming Space from WSL2

Reclaiming space is a two-step process:

1. remove the data you no longer need inside WSL (and Docker, if relevant)
2. shut WSL down completely and **compact the VHDX** so Windows can reclaim the unused blocks

Here’s the workflow.


##### Step 1: Confirm the Distro and Check Its State

Start by listing your installed distributions and verifying that the one you care about is running under WSL2:

```powershell
wsl -l -v
```

If you want to see only the currently running distros, use:

```powershell
wsl --list --running
```

This helps you understand which distribution is active and whether anything may still be holding the virtual disk open.


##### Step 2: Locate the `ext4.vhdx` File

The next step is to find the actual VHDX file used by your distro. A PowerShell pattern for `Ubuntu-22.04` looks like this:

```powershell
$Vhd = (Get-ChildItem -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss |
 Where-Object { $_.GetValue("DistributionName") -eq 'Ubuntu-22.04' }
).GetValue("BasePath") + "\ext4.vhdx"

Get-Item $Vhd | Select-Object FullName, Length
```

This gives you the **actual Windows-side file size**, which is what matters when your C: drive is filling up.


##### Step 3: Clean Up Inside Linux Before You Compact

Compacting is most effective **after** you remove the data you no longer need. If you only deleted some files manually, you may still have package caches, old logs, or other leftovers inside the distro.
Typical Ubuntu cleanup might include:

```bash
sudo apt clean
sudo apt autoremove -y
sudo journalctl --vacuum-time=7d
```

The exact commands depend on your distro and workloads, but the goal is always the same: reduce live data inside Linux before touching the VHDX.


##### Step 4: If You Use Docker, Clean That Too

In many WSL-based development environments, the biggest hidden disk consumer is not the distro itself but **Docker artifacts**: images, stopped containers, build cache, and sometimes unused volumes.
Useful commands:

```powershell
docker system df
docker system prune -a
```

If you truly want to remove unused volumes as well:

```powershell
docker system prune -a --volumes
```

Use that last option **carefully**. Volumes often contain persistent data that you may actually want to keep.


##### Step 5: Shut Down WSL Completely

Once cleanup is done, you need to stop all running WSL instances before compacting.

For a full shutdown:

```powershell
wsl --shutdown
```

If you want to target specific distros first:

```powershell
wsl --terminate Ubuntu-22.04
wsl --terminate docker-desktop
wsl --terminate docker-desktop-data
wsl --shutdown
```

If Docker Desktop is running, close it fully before proceeding; otherwise it may continue holding the VHDX open.


##### Step 6: Compact the Virtual Disk

This is the step that actually returns space to Windows.
Open **PowerShell as Administrator** or **Command Prompt as Administrator**, start DiskPart, and compact the VHDX:

```text
diskpart
select vdisk file="C:\Path\To\ext4.vhdx"
attach vdisk readonly
compact vdisk
detach vdisk
exit
```

If the compaction succeeds, you should see the `ext4.vhdx` file shrink and your free space on C: increase accordingly.


#### The Most Common Error: “The Process Cannot Access the File…”

If DiskPart reports that the file is being used by another process, it usually means **WSL or Docker still has the VHDX open**.
The recovery sequence is:

```powershell
wsl --list --running
wsl --terminate Ubuntu-22.04
wsl --terminate docker-desktop
wsl --terminate docker-desktop-data
wsl --shutdown
```

After that, wait a few seconds and retry DiskPart.
If it still fails:

1. Reboot Windows
2. Do **not** reopen Ubuntu or Docker Desktop
3. Open **Admin PowerShell immediately**
4. Run DiskPart first

That usually resolves the file lock.


#### A One-Minute Checklist for Next Time

If you want the shortest possible version, this is it:

1. Find the path to `ext4.vhdx`
2. Check its size in PowerShell
3. Clean up your distro and Docker artifacts
4. Run `wsl --shutdown`
5. Compact the VHDX with DiskPart
6. Verify that the file size — and your C: usage — went down


#### Best Practices to Keep WSL from Eating Disk Space

A few habits make this much easier to manage over time:

##### 1. Clean package caches periodically
```bash
sudo apt clean
sudo apt autoremove -y
```

##### 2. Prune Docker regularly
```powershell
docker system prune -a
```

##### 3. Compact after deleting large amounts of data
If you remove many GBs from WSL, remember this rule: **deleted space inside Linux is not automatically returned to Windows**. 
Compacting the VHD should be part of your cleanup routine.

##### 4. Watch Docker-related distros
If you use Docker Desktop, `docker-desktop` and `docker-desktop-data` can become significant storage consumers.

##### 5. Avoid editing distro files directly in AppData
Use WSL itself or `\\wsl$` instead of manipulating the Linux filesystem directly under `AppData`.


#### Final Takeaway

The key lesson is simple: in WSL2, **deleting files inside Linux is not the same thing as freeing space on Windows**.

The virtual disk expands as needed, but it does not automatically hand space back once files are removed. Once you understand that model, the fix becomes routine:

**clean inside WSL, shut it down, compact the VHDX, and move on.**

That's all it takes.
