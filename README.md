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
  <a href="https://github.com/ansiabdo/radpro/releases/tag/v6.1.1"><strong>RADPRO v6.1.1</strong></a>
  &nbsp;·&nbsp;
  <code>linux/amd64</code> <code>linux/arm64</code>
  &nbsp;·&nbsp;
  <a href="https://github.com/ansiabdo/radpro/releases/download/v6.1.1/release-manifest.json">Signed release manifest</a>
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
> RADPRO v6.1.1 is for fresh installations. If you already run RADPRO, check the [signed upgrade guidance](#upgrading-and-rollback) before choosing an install option.

### Option A — Docker Compose (recommended)

For a fresh base installation, the versioned installer verifies release metadata and the Compose file, generates a database password, pulls the images, and starts RADPRO.

```bash
curl -fsSL https://github.com/ansiabdo/radpro/releases/download/v6.1.1/radpro-install.sh | sudo bash
```

To deploy from the release files directly, use `managed-compose.yml` for the standard stack or `sstp-compose.yml` for the SSTP deployment. Run one deployment per host. The published files read database credentials directly from the YAML, so the commands below set the same generated password in every service that needs it.

```bash
(
  set -euo pipefail
  umask 077
  mkdir "$HOME/radpro-6.1.1"
  cd "$HOME/radpro-6.1.1"

  release=https://github.com/ansiabdo/radpro/releases/download/v6.1.1
  compose=managed-compose.yml
  # To deploy with SSTP, change the line above to: compose=sstp-compose.yml

  curl -fsSLO "$release/$compose"
  curl -fsSLO "$release/SHA256SUMS"
  grep -F "  $compose" SHA256SUMS | sha256sum -c -

  password=$(openssl rand -hex 32)
  sed -i "s/change-me-strong-random-string/$password/g" "$compose"
  sudo docker compose -f "$compose" pull
  sudo docker compose -f "$compose" up -d
)
```

For SSTP, open **System → VPN → SSTP → Server** as a global superadmin. Select **Install SSTP runtime** if offered, configure the endpoint and TLS certificate, then select **Enable SSTP**. On each MikroTik, trust the issuing CA and enable server certificate and address verification.

### Option B — Native Linux

On a fresh AMD64 host, download the versioned native archive and its checksum from GitHub Releases. Run these commands from a clean working directory.

```bash
release=https://github.com/ansiabdo/radpro/releases/download/v6.1.1
curl -fsSLO "$release/radpro-6.1.1.tar.gz" &&
curl -fsSLO "$release/radpro-6.1.1.tar.gz.sha256" &&
sha256sum -c radpro-6.1.1.tar.gz.sha256 &&
tar -xzf radpro-6.1.1.tar.gz &&
sudo bash radpro-6.1.1/install.sh
```

### Verify the installation

Once services are up, run both checks on the RADPRO host. `/health` should report version `6.1.1` and status `ok`. `/health/radius` should return `ok`.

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
- **Container services.** The base stack includes the Web/API, background worker, RADPRO RADIUS service, FreeRADIUS, and PostgreSQL. The separate SSTP Compose file adds the SSTP controller. Additional services are available in the published Compose assets. [v6.1.1 release assets](https://github.com/ansiabdo/radpro/releases/expanded_assets/v6.1.1)

## Upgrading and rollback

1. **Back up first.** Verify that you can restore the database backup. Keep the matching RADPRO version, configuration, credentials, persistent volumes, and VPN state.
2. **Check the signed upgrade path.** v6.1.1 is a fresh-install baseline. Keep your current deployment in service until a signed path covers your installed version and deployment profile. Apply that path in a maintenance window, then verify API health, RADIUS authentication and accounting, and any SSTP tunnels. [Signed upgrade path](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/upgrade-path.json)
3. **Restore if needed.** Pause traffic and stop processes that write to the database. Preserve or reconcile writes made after cutover. Restore the pre-upgrade database, previous RADPRO runtime, and matching configuration and volumes together. Repeat the service checks before reopening traffic.

## Release verification and security

Official RADPRO releases use cryptographically signed release metadata. The signed manifest records asset hashes and container image digests. Use the published SHA-256 checksums to confirm that your downloads match the release, as shown in the install commands above. [SHA256SUMS](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/SHA256SUMS) · [Signed release manifest](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/release-manifest.json)

## Support and official links

- [RADPRO website](https://radpro.io)
- [GitHub Releases](https://github.com/ansiabdo/radpro/releases)
- [Docker Hub](https://hub.docker.com/r/ansiabdo/radpro)
- **Support** — ansi@radpro.io
