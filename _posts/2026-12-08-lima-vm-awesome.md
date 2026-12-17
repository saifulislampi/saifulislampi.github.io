---
layout: post
title: "Using Lima VM to sandbox coding agents on my Mac"
date: 2026-12-08
description: How I use a Linux VM on my Mac to sandbox coding agents and test HPC research code
tags: lima linux macos agents
categories: tools
---

For a while now, I have wanted a simple Linux VM on my Mac for two jobs that containers never handled quite the way I wanted.

First, I have been using coding agents more and more. I want to let them work on their own, install packages and try things without giving them access to my whole home folder.

Second, I frequently need to test code from my research projects, [Floability](https://floability.readthedocs.io/en/stable/) and [TaskVine](https://ccl.cse.nd.edu/software/taskvine/). That code usually runs on HPC frontends, so I need a platform that behaves like a full Linux machine before I move anything to a real cluster.

I tried Docker with `docker run -it`, and later VS Code devcontainers, mostly because I already had them installed. They worked, but neither felt like a real machine. Installed packages disappeared with the container. There was no systemd or sshd.

I asked Claude what my options were, and it pointed me to [Lima](https://lima-vm.io). I had heard the name but never tried it. Two minutes after installing, I had an Ubuntu VM.

## Getting started

```bash
brew install lima
limactl start --name=ubuntu-vm --cpus=4 --memory=8 template://ubuntu-lts
limactl shell ubuntu-vm
```

The first start downloads the image and takes a minute or two. After that it boots in seconds.

Commands I use every day:

```bash
limactl list               # all VMs and their status
limactl stop ubuntu-vm     # shut down, everything is kept
limactl start ubuntu-vm    # boot again
limactl delete ubuntu-vm   # remove completely
```

Stopping a VM keeps everything. My packages and conda environments are still there the next day.

## Sandboxing coding agents

I keep a separate VM for agents. It can only see one folder on my Mac.

```bash
mkdir -p ~/agent-work
limactl start --name=agentbox --cpus=2 --memory=4 \
  --mount-only ~/agent-work:w template://ubuntu-lts
```

`--mount-only` replaces the default home mount. `:w` makes the folder writable.

Open a shell in the VM:

```bash
limactl shell agentbox
```

Inside the VM, the folder shows up at its full Mac path, `/Users/you/agent-work`. The VM has its own home folder, so `~` is different there. I add a symlink so the short path works in both places. This is optional:

```bash
ln -s /Users/you/agent-work ~/agent-work   # replace "you" with your Mac username
```

Then I install Claude Code and start it:

```bash
curl -fsSL https://claude.ai/install.sh | bash
cd ~/agent-work/my-project   # without the symlink, use the full path
claude
```

I let the agent install packages and break things. I'd rather it break a VM than my laptop. If it makes a mess, I reset the VM:

```bash
limactl factory-reset agentbox
limactl start agentbox
```

My work in `~/agent-work` lives on the Mac, so it survives the reset. Everything else in the VM is wiped, so I add the symlink, install Claude Code and log in again.

Two caveats. The VM still has network access. And the agent can still change or delete files in the shared folder, so I use git there.

## Testing research code

By default, Lima mounts your Mac home folder read-only. I made my project folder writable by editing the VM config once:

```bash
limactl stop ubuntu-vm
limactl edit ubuntu-vm
```

```yaml
mounts:
  - location: "~/projects"
    writable: true
```

```bash
limactl start ubuntu-vm
```

My projects folder now shows up inside the VM at `/Users/you/projects`. I add the same kind of symlink here:

```bash
ln -s /Users/you/projects ~/projects
```

I edit on the Mac and run in Linux.

Inside the VM, I installed Miniforge and created an environment once:

```bash
conda create -n tv -c conda-forge python ndcctools
conda activate tv
```

Port forwarding starts automatically. I started Jupyter in the VM, opened `localhost:8888` on my Mac, and it was there. Same with my TaskVine manager.

```bash
jupyter lab --no-browser --port 8888
```

For VS Code, I added one line to the top of `~/.ssh/config` on my Mac:

```
Include ~/.lima/*/ssh.config
```

Then **Remote-SSH: Connect to Host** and pick `lima-ubuntu-vm`. The editor runs on my Mac. The terminal and Python run in the VM.

---

I still use containers for reproducible environments. But for agents and for testing, Lima is now my default. I wish I had tried it sooner. If you want WSL on a Mac, give it a try.
