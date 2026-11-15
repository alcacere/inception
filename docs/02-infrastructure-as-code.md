# 02 · Infrastructure as Code: Building the VM

The containers need a Linux host that is clean, reproducible, disposable, and fully
under our control. Instead of installing that host by hand, it is **described in
code** and built automatically:

```
Debian netinst ISO
   │
   ▼  Packer (virtualbox-iso builder)
   │    boots the ISO in a temporary VM
   │    types the boot command → the installer fetches preseed.cfg over HTTP
   │    unattended install → shell provisioners (Docker, users, SSH hardening)
   ▼
inception-debian.box   (versionable, shareable "golden image")
   │
   ▼  Vagrant (Vagrantfile)
   │    creates the VM, private network, synced project folder
   ▼
Running VM with Docker  →  make
```

**Professional relevance:** this is the *golden image* pattern used by cloud teams
(Packer → AMI / GCE image / Azure image). Building images ahead of time instead of
configuring servers by hand is what makes infrastructure **immutable**: you replace
servers instead of patching them.

---

## Virtualization and hypervisors

**What it is.** A virtual machine emulates a full computer (CPU, RAM, disk, NIC,
firmware) and runs its **own kernel**. The software that runs VMs is a **hypervisor**:

- **Type 1 (bare metal)** runs directly on hardware: KVM, Xen, ESXi, Hyper-V. All
  public clouds use these.
- **Type 2 (hosted)** runs as an application on a host OS: VirtualBox, VMware
  Workstation. It still uses CPU virtualization extensions (Intel VT-x / AMD-V)
  through a kernel module (`vboxdrv` for VirtualBox).

**Why here.** The VM gives a host where we have full root, can install Docker, edit
`/etc/hosts` and create data directories, without touching the developer's machine.
It also adds a strong isolation boundary around the whole stack.

**References**
- VirtualBox manual: <https://www.virtualbox.org/manual/>
- KVM: <https://linux-kvm.org/page/Main_Page>

---

## Unattended installation with Debian preseed

**What it is.** A preseed file is a list of pre-answered installer questions
(`d-i ...` lines) that the Debian installer reads, so it never stops to ask anything.
It is Debian's equivalent of Red Hat Kickstart or cloud-init's autoinstall.

**How it works.** At the ISO boot menu, Packer types kernel parameters:

```
install auto=true priority=critical preseed/url=http://<packer-host>:<port>/preseed.cfg
```

The installer downloads the file from Packer's built-in HTTP server and answers
itself: locale, keyboard, network, mirror, users, LVM partitioning, package
selection, GRUB, and a `late_command` hook for last-minute changes.

**Implementation details worth noting**
- `vm/packer/http/preseed.cfg` is a **template**. The user's password hash is injected
  at build time by Packer's `templatefile()` and served from memory through
  `http_content`. The rendered file with the hash is never written to disk.
- Root login is disabled. The admin works through `sudo`.
- Partitioning needs every `partman/confirm*` answer, or the install stops and waits.

**References**
- Preseeding guide: <https://www.debian.org/releases/stable/amd64/apb.en.html>
- Example file: <https://www.debian.org/releases/stable/example-preseed.txt>

---

## Packer

**What it is.** HashiCorp's tool for building machine images from a declarative
template written in **HCL2**.

**How the template is organized** (`vm/packer/`)

| Block | Purpose |
|---|---|
| `packer { required_plugins {…} }` | Pins the VirtualBox and Vagrant plugins (`packer init` downloads them) |
| `variable "…"` (`variables.pkr.hcl`) | Inputs: ISO URL + checksum, CPUs, RAM, disk, credentials |
| `source "virtualbox-iso" "debian"` | **How to build**: VM hardware, boot command, SSH communicator, shutdown command |
| `build { provisioner … post-processor … }` | **What to do** after the OS is installed (`provision.sh`, `cleanup.sh`) and how to package it (`.box`) |

**Security design of the build**
- `build-box.sh` generates a **random, single-use** build password (`openssl rand`) and
  its SHA-512 crypt hash, and passes them to Packer through `PKR_VAR_*` environment
  variables. They never touch disk or Git.
- The ISO is verified against its published **checksum** before use.
- After the build, password authentication over SSH is disabled. Only key-based access
  remains.

**Key commands**
```sh
packer init vm/packer       # install the pinned plugins
packer fmt vm/packer        # canonical formatting
packer validate vm/packer   # static validation
packer build vm/packer      # produce the .box
```

**References**
- Packer docs: <https://developer.hashicorp.com/packer/docs>
- VirtualBox ISO builder: <https://developer.hashicorp.com/packer/integrations/hashicorp/virtualbox/latest/components/builder/iso>
- Vagrant post-processor: <https://developer.hashicorp.com/packer/integrations/hashicorp/vagrant/latest/components/post-processor/vagrant>

---

## Vagrant

**What it is.** HashiCorp's tool for managing the **lifecycle** of development VMs
from a `Vagrantfile` (Ruby DSL): create, boot, provision, SSH, suspend, destroy.

**Why both Packer and Vagrant?** They have different jobs. Packer *builds* the image
once. Vagrant *runs* instances of it, configures networking and syncs the project
into it. The same split exists in the cloud: an image pipeline produces the image, and
Terraform or an autoscaling group runs it.

**The Vagrant box contract** (what the Packer image must provide)
- A `vagrant` user with passwordless `sudo`.
- Vagrant's public bootstrap key in `authorized_keys`. Vagrant swaps it for a freshly
  generated key pair on the first `vagrant up`.
- An enabled SSH server.

**Configuration in this project** (`vm/Vagrantfile`)
- `private_network` with a fixed IP (`192.168.56.42`), so the host can reach the stack.
- `synced_folder` of type **rsync**. It excludes `.git/`, `secrets/` and `srcs/.env`,
  so credentials stay on the machine that generated them.
- Resource limits (2 vCPU, 4 GB RAM) and a GUI with a browser for in-VM testing.

**Reaching the site from a browser**
1. **Host-only network:** add `192.168.56.42 <domain>` to the host's `/etc/hosts`.
2. **Browser inside the VM:** the VM's own `/etc/hosts` resolves the domain. No host
   changes are needed.

**Key commands** (wrapped by `make vm-*`)
```sh
vagrant up | ssh | halt | reload | suspend | resume | destroy -f
vagrant rsync / rsync-auto      # push code changes into the VM
```

**References**
- Vagrant docs: <https://developer.hashicorp.com/vagrant/docs>
- Creating a base box: <https://developer.hashicorp.com/vagrant/docs/boxes/base>
- Rsync synced folders: <https://developer.hashicorp.com/vagrant/docs/synced-folders/rsync>

---

## Installing Docker the supported way

`vm/packer/scripts/provision.sh` follows Docker's official procedure instead of using
the distribution package:

1. Remove conflicting packages (`docker.io`, `podman-docker`, old `docker-compose`, …).
2. Install Docker's GPG key into `/etc/apt/keyrings/` and add a **signed-by**
   repository entry, so packages are verified against that key only.
3. Install `docker-ce`, `containerd.io`, `docker-buildx-plugin` and
   `docker-compose-plugin` (Compose v2: `docker compose`, with a space).
4. Configure log rotation in `/etc/docker/daemon.json` so container logs can't fill
   the disk.
5. Add the project user to the `docker` group.

> **Security note.** Membership in the `docker` group is **equivalent to root**:
> anyone who can talk to the Docker socket can start a container that mounts `/`.
> Grant it only on single-tenant machines like this VM.

**References**
- Install on Debian: <https://docs.docker.com/engine/install/debian/>
- Post-installation steps: <https://docs.docker.com/engine/install/linux-postinstall/>
- Daemon attack surface: <https://docs.docker.com/engine/security/#docker-daemon-attack-surface>

---

## Local name resolution

Without a public DNS record, the domain is mapped to an IP in `/etc/hosts`, which is
consulted before DNS according to the order in `/etc/nsswitch.conf`. The project's
validation step (`check-env.sh`) refuses to start if the domain doesn't resolve, so
you get a clear error at startup instead of a confusing TLS or connection error later.

**Reference:** `man 5 hosts`
