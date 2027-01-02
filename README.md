<h1 align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/brand/radpro-readme-cover-compact.webp">
    <img src="assets/brand/radpro-readme-cover.webp" alt="RADPRO — RADIUS and billing for MikroTik ISPs" width="1400">
  </picture>
</h1>

<p align="center"><strong>English</strong> · <a href="./README.ar.md" lang="ar" dir="rtl">العربية</a></p>

<p align="center">
  <a href="#quick-start"><img src="assets/readme/quick-start.svg" width="127" height="36" alt="Quick Start"></a>
  &nbsp;
  <a href="https://github.com/ansiabdo/radpro/releases"><img src="assets/readme/releases.svg" width="111" height="36" alt="Releases"></a>
  &nbsp;
  <a href="https://hub.docker.com/r/ansiabdo/radpro"><img src="assets/readme/docker.svg" width="127" height="36" alt="Docker Hub"></a>
  &nbsp;
  <a href="#support-and-official-links"><img src="assets/readme/support.svg" width="106" height="36" alt="Support"></a>
</p>

<p align="center">
  <a href="https://github.com/ansiabdo/radpro/releases/tag/v6.3.0"><strong>RADPRO v6.3.0</strong></a>
  &nbsp;·&nbsp;
  <code>linux/amd64</code> <code>linux/arm64</code>
  &nbsp;·&nbsp;
  <a href="https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json">Signed release manifest</a>
</p>

Manage PPPoE and Hotspot users, prepaid cards, plans, quotas, and live sessions from one web console. RADPRO uses FreeRADIUS for authentication and accounting, provides company-scoped administration, and supports SSTP and L2TP/IPsec tunnels for router connectivity.

## System requirements

| Component | Requirement |
|---|---|
| Docker host | Ubuntu or Debian on AMD64 or ARM64, with Docker Engine and the Compose v2 plugin or newer (`docker compose`). The installer checks for both. |
| Native host | The commands below target Ubuntu Server 24.04 LTS on AMD64 with systemd and `sudo` access. |
| PostgreSQL | The published Compose files bundle PostgreSQL **16.15**. On Ubuntu 24.04, the native installer uses PostgreSQL **16**. |
| VPN host | SSTP requires `/dev/ppp`, kernel PPP support, and working nftables support. L2TP/IPsec also requires host kernel support for L2TP and IPsec. |

| Service | Inbound ports |
|---|---|
| Web/API | TCP **8000** for direct Docker access. Native nginx defaults to TCP **80**. If you use an HTTPS reverse proxy, allow TCP **443** on that proxy. |
| RADIUS | UDP **1812** for authentication and **1813** for accounting, from authorized MikroTik routers. |
| SSTP | TCP **443** by default. Choose another free port, such as **8443**, if HTTPS already uses 443 on the same address. |
| L2TP/IPsec | UDP **500** and **4500** to the IPsec endpoint. Allow L2TP on UDP **1701** through IPsec. |

## Quick start

> [!IMPORTANT]
> Choose just one method below for a fresh installation. If you already run RADPRO, check the [signed upgrade guidance](#upgrading-and-rollback) before choosing an install option.

Use a trusted copy of this guide. Each example checks the SHA-256 digest of the versioned checksum list before checking the installer. These checks detect changed downloads. They do not authenticate a replaced guide. Keep signed release verification enabled. If verification fails, stop and check the release version and source.

### Option A — Docker Compose (recommended)

For a fresh base installation, the versioned installer verifies release metadata and the Compose file, generates a database password, pulls the images, and starts RADPRO.

Use Ubuntu or Debian on AMD64 or ARM64 with Bash, curl, sudo and sha256sum. Run the block as a user with sudo access. The installer can install Docker Engine and Compose, generates credentials and stores the configuration in `/opt/samm-docker`. Protect this directory and its backups.

```bash
(
  set -eu
  work=$(mktemp -d)
  cd "$work"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  curl -fsSL 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install.sh' -o radpro-install.sh
  grep -E '^[0-9a-f]{64}  radpro-install\.sh$' SHA256SUMS | sha256sum -c -
  sudo bash ./radpro-install.sh
)
```

To deploy from the release files directly, use `managed-compose.yml` for the standard stack or `sstp-compose.yml` for the SSTP deployment. Run one deployment per host. The published files read database credentials directly from the YAML, so the commands below set the same generated password in every service that needs it. Install OpenSSL first. The example generates a separate private bridge token. Back up the resulting file securely.

```bash
(
  set -euo pipefail
  umask 077
  mkdir "$HOME/radpro-6.3.0"
  cd "$HOME/radpro-6.3.0"

  release=https://dl.yemed.net/releases/download/v6.3.0
  compose=managed-compose.yml
  # To deploy with SSTP, change the line above to: compose=sstp-compose.yml

  curl -fsSL "$release/$compose" -o "$compose"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  awk -v name="$compose" '$2 == name' SHA256SUMS | sha256sum -c -

  password=$(openssl rand -hex 32)
  token=$(openssl rand -hex 32)
  sed -i -e "s/change-me-strong-random-string/$password/g" \
         -e "s/change-me-random-token/$token/g" "$compose"
  sudo docker compose -f "$compose" config --quiet
  sudo docker compose -f "$compose" pull
  sudo docker compose -f "$compose" up -d
)
```

For SSTP, open **System → VPN → SSTP → Server** as a global superadmin. Select **Install SSTP runtime** if offered, configure the endpoint and TLS certificate, then select **Enable SSTP**. On each MikroTik, trust the issuing CA and enable server certificate and address verification.

### Option B — Native Linux

On a fresh AMD64 host, download the archive from GitHub and its checksums from Yemed. The commands create a private working directory and verify the files before extraction.

```bash
(
  set -euo pipefail
  umask 077
  work=$(mktemp -d)
  cd "$work"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/radpro-6.3.0.tar.gz.sha256' -o radpro-6.3.0.tar.gz.sha256
  grep -F '  radpro-6.3.0.tar.gz.sha256' SHA256SUMS | sha256sum -c -
  curl -fsSL 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-6.3.0.tar.gz' -o radpro-6.3.0.tar.gz
  sha256sum -c radpro-6.3.0.tar.gz.sha256
  tar -xzf radpro-6.3.0.tar.gz
  sudo bash radpro-6.3.0/install.sh
)
```

### Option C — Windows

Use Windows 10 or 11 Pro, Enterprise or Education with hardware virtualization and Hyper-V available. Open PowerShell as Administrator. Multipass creates a bridged Ubuntu VM. Choose an unused LAN address for the VM and reserve it. If Windows blocks the script, follow your organization’s script approval process.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $dir = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString()))
    $list = Join-Path $dir.FullName 'SHA256SUMS'
    $file = Join-Path $dir.FullName 'radpro-install-windows.ps1'
    Invoke-WebRequest -UseBasicParsing -Uri 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -OutFile $list
    if ((Get-FileHash $list -Algorithm SHA256).Hash -ne 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1') { throw 'Unexpected SHA256SUMS' }
    $line = @(Get-Content $list | Where-Object { $_ -cmatch '^[0-9a-f]{64}  radpro-install-windows\.ps1$' })
    if ($line.Count -ne 1) { throw 'Missing or duplicate installer hash' }
    Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install-windows.ps1' -OutFile $file
    if ((Get-FileHash $file -Algorithm SHA256).Hash -ne $line[0].Substring(0,64)) { throw 'Installer hash mismatch' }
    & $file
}
```

### Verify the installation

1. Wait for startup and open the admin address printed by the installer on a trusted network. Change the initial password immediately. Configure HTTPS before allowing remote access.
2. Register the MikroTik router in RADPRO. Configure the same private RADIUS secret on both ends. Use the Linux host or Windows VM address. Allow UDP 1812 for authentication and UDP 1813 for accounting only from authorized routers.
3. Create a plan and a test user. Confirm authentication, session visibility and usage updates before moving customers. If accounting is missing, check the router source address, firewall and shared secret.

Once services are up, run both checks on the RADPRO host. `/health` should report version `6.3.0` and status `ok`. `/health/radius` should return `ok`. For Windows, run them inside the Ubuntu VM. Adjust the port if you changed it.

```bash
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/health/radius
```

Confirm a test login and accounting update from a MikroTik router. If you enabled SSTP, also confirm that the router reconnects with certificate verification enabled.

## What’s included

- **RADIUS and accounting.** Authenticate MikroTik PPPoE and Hotspot users, enforce plan quotas, and track active sessions and usage.
- **Hotspot cards.** Manage card groups, export them as CSV or TXT, and disconnect individual live sessions. Enable Hotspot MAC Protection per router, starting in **Log Only** if you want to review suspicious logins before enforcing a policy.
- **Router management.** Review Router User Manager imports before applying them. Use SSTP to connect RouterOS 6 and 7 routers that share a public IP address, or use L2TP/IPsec where it fits your network.
- **Administration and messaging.** Manage companies and operator access. Optional services provide notifications, Telegram, and a WhatsApp QR bridge.
- **Container services.** The base stack includes the Web/API, background worker, RADPRO RADIUS service, FreeRADIUS, and PostgreSQL. The separate SSTP Compose file adds the SSTP controller. Additional services are available in the published Compose assets. [v6.3.0 release assets](https://github.com/ansiabdo/radpro/releases/expanded_assets/v6.3.0)

## Upgrading and rollback

1. **Back up first.** Verify that you can restore the database backup. Keep the matching RADPRO version, configuration, credentials, persistent volumes, and VPN state.
2. **Check the signed upgrade path.** Use the built-in updater. You can upgrade from v6.2.5 or v6.2.6 to v6.3.0 when your updater offers the signed path for your deployment. The upgrade applies database migrations 0329–0332. Each path names its own starting version for fallback. Keep that version’s installer or images locally before upgrading. An application fallback does not undo the database migrations. Follow each offered step from older versions. Keep your current deployment in service until a signed path covers your installed version and deployment profile. Apply that path in a maintenance window, then verify API health, RADIUS authentication and accounting, and any SSTP tunnels. [Signed upgrade path](https://dl.yemed.net/releases/download/v6.3.0/upgrade-path.json)
3. **Restore if needed.** Pause traffic and stop processes that write to the database. Preserve or reconcile writes made after cutover. Restore the pre-upgrade database, previous RADPRO runtime, and matching configuration and volumes together. Repeat the service checks before reopening traffic.

## Release verification and security

Official RADPRO releases use cryptographically signed release metadata. The signed manifest records asset hashes and container image digests. Use the published SHA-256 checksums to confirm that your downloads match the release, as shown in the install commands above. [SHA256SUMS](https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS) · [Signed release manifest](https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json)

Starting with v6.2.6, supported updaters can also fetch files for the same version from the RADPRO download site if GitHub is unavailable. They verify the files against signed release metadata.

## Downloads for v6.3.0

[Release notes](https://dl.yemed.net/releases/download/v6.3.0/6.3.0.md) · [Image tags](https://hub.docker.com/r/ansiabdo/radpro/tags)

The version pin applies to initial installation. Review automatic update settings after setup. If no supported path appears, contact Yemed.

Use files from one version throughout. For manual deployments, keep each Compose file with its matching updater. Replace placeholder secrets before starting services.

| Purpose | Files |
|---|---|
| Installers | [radpro-install.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install.sh) · [radpro-install-windows.ps1](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install-windows.ps1) |
| Native archive | [radpro-6.3.0.tar.gz](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-6.3.0.tar.gz) · [radpro-6.3.0.tar.gz.sha256](https://dl.yemed.net/releases/download/v6.3.0/radpro-6.3.0.tar.gz.sha256) |
| Docker | [docker-compose.yml](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/docker-compose.yml) · [host-updater.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/host-updater.sh) |
| Alternate filenames | [radpro-docker-compose.yml](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-docker-compose.yml) · [radpro-host-updater.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-host-updater.sh) |
| Verification | [SHA256SUMS](https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS) · [release-manifest.json](https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json) · [upgrade-path.json](https://dl.yemed.net/releases/download/v6.3.0/upgrade-path.json) |
| Additional profiles | [managed-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/managed-compose.yml) · [full-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/full-compose.yml) · [sstp-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/sstp-compose.yml) · [radpro-docker-compose.mikrotik.yml](https://dl.yemed.net/releases/download/v6.3.0/radpro-docker-compose.mikrotik.yml) |

## Support and official links

- [RADPRO website](https://radpro.io)
- [GitHub Releases](https://github.com/ansiabdo/radpro/releases)
- [Docker Hub](https://hub.docker.com/r/ansiabdo/radpro)
- **Support** — ansi@radpro.io
