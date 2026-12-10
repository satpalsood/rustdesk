# Ask Experts 247 — Coolify Deployment & Build Guide

## Step 1: DNS Setup
Create two DNS `A` records pointing to your Coolify VPS IP address:
- `remote.askexperts247.com` -> `<YOUR_VPS_IP>` (make sure Cloudflare proxy is **OFF / DNS only**, because TCP/UDP ports `21115–21117` are not proxied by Cloudflare)
- `portal.askexperts247.com` -> `<YOUR_VPS_IP>`
- *(Optional)* `support.askexperts247.com` -> `<YOUR_VPS_IP>` (for the static HTML download page)

## Step 2: Open Firewall Ports on the VPS
Run on your VPS:
```bash
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
sudo ufw reload
```
Also open `21115–21119/tcp` and `21116/udp` in your cloud provider's firewall (Hetzner/DigitalOcean/AWS Security Group, etc.).

## Step 3: Deploy the Server Stack in Coolify
1. In Coolify, go to **Project -> New Resource -> Docker Compose**.
2. Paste the contents of [`deploy/docker-compose.yml`](docker-compose.yml).
3. In Coolify's service settings for `rustdesk-api`:
   - Set **Domains** to `https://portal.askexperts247.com:21114`.
4. Click **Deploy**.
   - Ignore Coolify's port-mapping inputs for `hbbs` and `hbbr` since they use `network_mode: host`.

## Step 4: Retrieve Your Server Public Key (`id_ed25519.pub`)
Once `hbbs` starts, grab the generated public key from the container:
```bash
docker exec askexperts247-hbbs cat /root/id_ed25519.pub
```
Copy this entire key string (e.g. `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=`).

## Step 5: Log Into Your Technician Web Portal
Open `https://portal.askexperts247.com` in your browser:
- Check the initial admin password from the container logs:
  ```bash
  docker logs askexperts247-portal
  ```
- Log in, change the admin password immediately, and create accounts for your technicians.

## Step 6: Build Your Rebranded Windows & macOS Apps via GitHub Actions
1. Push this repo to GitHub (`https://github.com/satpalsood/rustdesk`).
2. In your GitHub repo, go to **Settings -> Secrets and variables -> Actions -> Variables** and add:
   - Name: `RS_PUB_KEY`
   - Value: *(paste your `id_ed25519.pub` from Step 4)*
3. Go to **Actions -> Build Ask Experts 247 (Windows & macOS) -> Run workflow**.
4. Once finished (~25–40 mins), GitHub will publish a Release containing:
   - `askexperts247-x86_64.exe` (Windows Quick Support)
   - `askexperts247-x86_64.msi` (Windows Managed Installer)
   - `askexperts247-aarch64.exe` / `.msi` (Windows ARM64)
   - `askexperts247-aarch64.dmg` (macOS Apple Silicon)
   - `askexperts247-x86_64.dmg` (macOS Intel)

## Step 7: Deploy the Client Download Page on Coolify
1. In Coolify, create a **Static Site** (or Nginx container) serving `deploy/download-page/` on `https://support.askexperts247.com`.
2. Make sure `RELEASE_BASE_URL` in `deploy/download-page/index.html` matches your GitHub Releases URL (or point it to local files if you upload the installers directly).
