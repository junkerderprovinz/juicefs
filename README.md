<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
  <img src=".github/assets/banner.png" alt="JuiceFS" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/junkerderprovinz/juicefs/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/juicefs/build.yml?branch=main&label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/juicedata/juicefs"><img src="https://img.shields.io/badge/Upstream-JuiceFS-3a7afe?style=for-the-badge&logo=go&logoColor=white" alt="Upstream JuiceFS" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-yellow?style=for-the-badge&logo=apache&logoColor=white" alt="License" height="36"></a>
</p>

<p align="center">
<b>JuiceFS</b> keeps file metadata in a database and file contents in an object
store. This container runs its <b>S3 gateway</b>, so everything on your server
that speaks S3 can talk to it. The official binary, unmodified, supervised by
s6-overlay. The file system is created on first boot, so there is no console
step between installing the template and using it.
</p>

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [Getting started](#5-getting-started)
6. [How AI is used here](#6-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <a href="https://ca.unraid.net/apps/juicefs-14sugi10m394v9"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="Install from Unraid&#x27;s Community Applications" width="168.773" height="54.278"></a>
  <a href="https://mos-official.net/apps.html?search=JuiceFS"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/juicefs/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/download-buttons/buttons.svg?v=6b5fa2d91f28#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

The buckets and files in these pictures are made up.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/screenshots/juicefs-1.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/screenshots/juicefs-1-light.png" alt="The object browser of the JuiceFS gateway with seven buckets on the left and seven backup files in the bucket backups" width="100%"></picture></p>

### Your buckets, in any browser

The S3 gateway brings its own object browser on port 9000. Sign in with your S3 keys to look around, upload a file or fetch one back.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/screenshots/juicefs-2.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/juicefs/main/.github/assets/screenshots/juicefs-2-light.png" alt="The end of the JuiceFS container log with the line JUICEFS IS READY and a note about the generated secret key" width="100%"></picture></p>

### Ready on the first start

The container creates the file system for you, and the log tells you when it is up. It also says where to find the secret key it made.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

- **JuiceFS as an ordinary container.** Upstream offers a Docker volume plugin, which Unraid cannot install from a template, and the `juicedata/mount` image, which wants the whole command line written by hand. Here every setting is an environment variable, so every setting is a field in the template.
- **No console step.** The file system is created on the first start. Every later start finds it and leaves it alone, so a volume is never formatted twice.
- **S3 on port 9000, without FUSE.** The gateway needs neither `--privileged` nor shared mount propagation. Clients can create as many buckets as they like; set `MULTI_BUCKETS=false` for upstream's single bucket named after the volume.
- **Metadata where you want it.** SQLite under `/config` by default, so a fresh install needs nothing else. A Redis or Postgres URL in `META_URL` moves it to a database several machines can share.
- **Chunks, not files.** JuiceFS stores contents as chunks, so `/data` shows its own layout and not your file names. If you want an S3 API in front of a share you can still browse, VersityGW is the better fit.
- **The official binary.** It comes from the upstream release and is checked against the published SHA256 during the build.

<br>

<p><a id="5-getting-started" href="#5-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-getting-started-dark.svg"><img src=".github/assets/sections/5-getting-started.svg" alt="5. Getting started" width="100%"></picture></a></p>

On Unraid, install JuiceFS from [Community Applications](https://ca.unraid.net/apps/juicefs-14sugi10m394v9) and start it. Nothing else is required. Anywhere else, one container is enough:

```sh
docker run -d --name juicefs -p 9000:9000 \
  -v /path/to/config:/config \
  -v /path/to/data:/data \
  junkerderprovinz/juicefs:latest
```

The log says `JUICEFS IS READY` once the gateway is up. The access key is `juicefs`. Without `S3_ROOT_PASSWORD` the container generates a secret key and writes it to `/config/.s3_root_password`; one you set yourself needs at least 8 characters. Then point any S3 client at it:

```bash
aws --endpoint-url http://<server>:9000 s3 mb s3://backups
aws --endpoint-url http://<server>:9000 s3 cp ./file.txt s3://backups/
```

With AWS CLI 2.38 or newer, uploads fail with `XAmzContentSHA256Mismatch` until you set `AWS_REQUEST_CHECKSUM_CALCULATION=when_required`, or `request_checksum_calculation = when_required` in `~/.aws/config`. The gateway does not accept the checksum those versions send by default ([juicedata/juicefs#7723](https://github.com/juicedata/juicefs/issues/7723)).

`STORAGE`, `BUCKET` and `VOLUME_NAME` are read only when the file system is created, so choose them before the first start. They accept every backend JuiceFS supports, such as another S3 server or Backblaze B2 instead of the local disk.

Back up the metadata and the object store together, which with the defaults means `/config` and `/data`. The chunks are unreadable without the metadata, so a backup of `/data` alone is not a backup.

### Other Docker hosts

[compose.yaml](compose.yaml) runs JuiceFS on any Linux server with Docker. Put it in a folder of its own and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install JuiceFS from the [MOS Hub](https://mos-official.net/apps.html?search=JuiceFS).

### Proxmox VE

JuiceFS runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, JuiceFS needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/juicefs` on the host. Proxmox still calls this a technology preview.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install juicefs
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for JuiceFS and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/juicefs`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for JuiceFS and paste [compose.yaml](compose.yaml).

On its first start the container takes over the folders under `volumes`. Set `PUID` and `PGID` to your own user's IDs so the files stay yours and you can still open them over the network. `id` over SSH shows them, and the first user on a Synology is usually 1026 in group 100.

JuiceFS needs the FUSE device `/dev/fuse` on the NAS.

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="6-how-ai-is-used-here" href="#6-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/6-how-ai-is-used-here.svg" alt="6. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas or feature requests? Please [open a GitHub issue](https://github.com/junkerderprovinz/juicefs/issues).

<sub>JuiceFS is made by Juicedata and ships here unmodified under the Apache-2.0 licence.</sub>
