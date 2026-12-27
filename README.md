# Jitsi Meet with Jibri Recording on AWS EC2 (Docker)

Video meetings (Jitsi) on one server, meeting recording (Jibri) on another.

**Status:** meetings and recording are working.

## Architecture

```mermaid
flowchart LR
    U[Users] -->|"HTTPS 443"| W
    U -->|"Audio/Video UDP 10000"| V
    subgraph JITSI["Jitsi server"]
        W[web]
        P[prosody]
        F[jicofo]
        V[jvb]
        W --> P
        F --> P
        V --> P
    end
    subgraph REC["Jibri server"]
        J[jibri] --> R[(MP4 recordings)]
    end
    J -->|"Login: XMPP 5222"| P
    J -->|"Joins meeting: 443"| W
```

---

## 1. Create the servers

Launch two EC2 instances:

| Setting | Value |
|---|---|
| Names | `Jitsi`, `Jibri` |
| Type | m7i-flex.large |
| OS | Ubuntu 24.04 |
| Storage | 50 GB gp3 |
| Key pair | Same SSH key for both |

Allocate **two Elastic IPs** and attach one to each server.

**Jitsi security group (inbound):**

| Port | Source | Purpose |
|---|---|---|
| 22/tcp | My IP | SSH |
| 80/tcp | 0.0.0.0/0 | HTTP |
| 443/tcp | 0.0.0.0/0 | Meeting page |
| 10000/udp | 0.0.0.0/0 | Audio and video |
| 5222/tcp | `<JIBRI_IP>/32` | Jibri login |
| All ICMP - IPv4 | `<JIBRI_IP>/32` | Ping test |

> **Replace** `<JIBRI_IP>` with your Jibri Elastic IP (keep `/32`).

**Jibri security group (inbound):** only 22/tcp from My IP.

---

## 2. Connect (from your laptop)

> **Replace** `<key.pem>` with your key file name, and `<SERVER_IP>` with the Elastic IP of the server you are connecting to.

```bash
ssh -i <key.pem> ubuntu@<SERVER_IP>
```
- `ssh`: connect to a remote server
- `-i`: your key file
- `ubuntu`: username

---

## 3. Install Docker (both servers)

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg unzip
```
- `sudo`: run as administrator
- `apt update`: refresh the package list
- `apt install -y`: install and answer yes automatically
- `ca-certificates curl gnupg unzip`: HTTPS checks, downloading, keys, unzipping

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
- `install -m 0755 -d`: create a folder with these permissions
- `curl -f -s -S -L`: fail on errors, stay quiet, still show errors, follow redirects
- `|`: pass output to the next command
- `gpg --dearmor -o`: convert the key and save it
- `chmod a+r`: everyone can read it

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
- `echo`: print the repository line
- `\`: continue on the next line
- `deb ... stable`: Docker's stable package source
- `$(dpkg --print-architecture)`: your CPU type
- `signed-by=`: key that verifies packages
- `. /etc/os-release && echo`: load OS details and print the Ubuntu codename
- `sudo tee`: write the line to the file as administrator
- `> /dev/null`: hide output

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
docker compose version
```
- `docker-ce`, `docker-ce-cli`: Docker engine and command
- `containerd.io`: runs containers
- `buildx`, `compose` plugins: build images, run several containers
- `systemctl enable --now`: start at boot and start now
- `usermod -aG docker $USER`: add your user (`-a` append, `-G` group) to the docker group
- `newgrp docker`: apply the group now
- `docker compose version`: confirm the install

---

## 4. Download Jitsi (both servers)

```bash
mkdir -p ~/jitsi && cd ~/jitsi
wget $(wget -q -O - https://api.github.com/repos/jitsi/docker-jitsi-meet/releases/latest | grep zip | cut -d\" -f4)
unzip stable-*
cd jitsi-docker-jitsi-meet-*
```
- `mkdir -p`: create the folder if missing
- `&& cd`: then move into it
- `wget`: download a file
- `-q -O -`: quietly print the result instead of saving it
- `grep zip | cut -d\" -f4`: pick out the ZIP link
- `unzip stable-*`: extract the download (`*` matches any number)

---

## 5. Set up Jitsi (Jitsi server)

### 5.1 Settings file, folders, passwords

```bash
cp env.example .env
mkdir -p ~/.jitsi-meet-cfg/{web,transcripts,prosody/config,prosody/prosody-plugins-custom,jicofo,jvb,jigasi,jibri}
mkdir -p ~/.jitsi-meet-cfg/storage/{web,prosody,transcripts}
./gen-passwords.sh
nano .env
```
- `cp`: copy the sample settings
- `mkdir -p {a,b}`: create several folders at once
- `storage` folders: needed by newer Jitsi versions
- `./gen-passwords.sh`: write random passwords into `.env`
- `nano`: text editor. Save with `Ctrl+O`, `Enter`; exit with `Ctrl+X`

Set these in `.env` (no space after `=`):

> **Replace** `<JITSI_IP>` with your Jitsi Elastic IP.

```
CONFIG=~/.jitsi-meet-cfg
HTTP_PORT=80
HTTPS_PORT=443
DISABLE_HTTPS=0
ENABLE_HTTP_REDIRECT=1
PUBLIC_URL=https://<JITSI_IP>
TZ=Asia/Karachi
XMPP_PORT=5222
ENABLE_LETSENCRYPT=0
ENABLE_XMPP_WEBSOCKET=1
ENABLE_RECORDING=1
ENABLE_FILE_RECORDING_SERVICE=1
ENABLE_LIVESTREAMING=1
JVB_ADVERTISE_IPS=<JITSI_IP>
DOCKER_HOST_ADDRESS=<JITSI_IP>
```

Do not overwrite the generated passwords.

### 5.2 Open port 5222

```bash
nano docker-compose.yml
```
- `nano`: text editor

Under the `prosody:` service, add (aligned with `expose:`):

```yaml
        ports:
            - '5222:5222'
```
- `ports`: publish a container port
- `5222:5222`: server port : container port

### 5.3 Start and check

```bash
docker compose up -d
docker compose ps
```
- `up -d`: start containers in the background
- `ps`: show status and ports

`web`, `prosody`, `jicofo` and `jvb` should be **Up**, with ports 80, 443, 5222 and 10000.

Open `https://<JITSI_IP>`. Click **Advanced**, then **Continue** (the certificate is self-signed), and join a room.

> **Replace** `<JITSI_IP>` with your Jitsi Elastic IP.

---

## 6. Set up Jibri (Jibri server)

### 6.1 Get the passwords (on Jitsi)

```bash
grep -E "^JIBRI_(RECORDER|XMPP)_PASSWORD" .env
```
- `grep -E`: find lines matching a pattern
- `^`: start of line
- `|`: either word

Keep these private. Do **not** run `gen-passwords.sh` on Jibri.

### 6.2 Settings (on Jibri)

```bash
mkdir -p ~/.jitsi-meet-cfg/jibri
nano .env
```
- `mkdir -p`: create the data folder
- `nano`: create or edit the settings file

> **Replace** `<JITSI_IP>` with your Jitsi Elastic IP. Replace `<RECORDER_PASSWORD>` and `<XMPP_PASSWORD>` with the `JIBRI_RECORDER_PASSWORD` and `JIBRI_XMPP_PASSWORD` values from Jitsi's `.env` (step 6.1).

```
CONFIG=~/.jitsi-meet-cfg
TZ=Asia/Karachi
JITSI_IMAGE_VERSION=stable
RESTART_POLICY=unless-stopped
PUBLIC_URL=https://<JITSI_IP>
XMPP_SERVER=<JITSI_IP>
XMPP_PORT=5222
XMPP_TRUST_ALL_CERTS=1
IGNORE_CERTIFICATE_ERRORS=true
ENABLE_RECORDING=1
JIBRI_RECORDER_USER=recorder
JIBRI_RECORDER_PASSWORD=<RECORDER_PASSWORD>
JIBRI_XMPP_USER=jibri
JIBRI_XMPP_PASSWORD=<XMPP_PASSWORD>
JIBRI_BREWERY_MUC=jibribrewery
JIBRI_STRIP_DOMAIN_JID=muc
JIBRI_PENDING_TIMEOUT=90
JIBRI_RECORDING_DIR=/config/recordings
JIBRI_LOGS_DIR=/config/logs
```

The two certificate settings are for **testing only**.

### 6.3 `jibri.yml`

```yaml
services:
  jibri:
    image: jitsi/jibri:${JITSI_IMAGE_VERSION:-stable}
    container_name: jibri
    restart: ${RESTART_POLICY:-unless-stopped}
    shm_size: "2gb"
    cap_add:
      - SYS_ADMIN
    volumes:
      - ${CONFIG}/jibri:/config
    environment:
      - DISPLAY=:0
      - IGNORE_CERTIFICATE_ERRORS
      - PUBLIC_URL
      - TZ
      - XMPP_SERVER
      - XMPP_PORT
      - XMPP_DOMAIN
      - XMPP_AUTH_DOMAIN
      - XMPP_INTERNAL_MUC_DOMAIN
      - XMPP_MUC_DOMAIN
      - XMPP_RECORDER_DOMAIN
      - XMPP_TRUST_ALL_CERTS
      - JIBRI_XMPP_USER
      - JIBRI_XMPP_PASSWORD
      - JIBRI_BREWERY_MUC
      - JIBRI_RECORDER_USER
      - JIBRI_RECORDER_PASSWORD
      - JIBRI_RECORDING_DIR
      - JIBRI_FINALIZE_RECORDING_SCRIPT_PATH
      - JIBRI_STRIP_DOMAIN_JID
      - JIBRI_PENDING_TIMEOUT
      - JIBRI_LOGS_DIR
```

### 6.4 Test and start

> **Replace** `<JITSI_IP>` with your Jitsi Elastic IP.

```bash
ping -c 4 <JITSI_IP>
nc -zv <JITSI_IP> 443
nc -zv <JITSI_IP> 5222
docker compose -f jibri.yml up -d --force-recreate
docker logs --tail=30 jibri
```
- `ping -c 4`: send 4 test packets
- `nc -z -v`: check a port and show the result
- `-f jibri.yml`: use the Jibri file
- `--force-recreate`: apply new settings
- `logs --tail=30`: last 30 messages

---

## 7. Record

1. Join a meeting at `https://<JITSI_IP>` (replace `<JITSI_IP>` with your Jitsi Elastic IP).
2. Click **More actions (three dots)**, then **Start recording**.
3. Stop after a short test.

Find the file on Jibri:

```bash
find ~/.jitsi-meet-cfg/jibri/recordings -name "*.mp4"
```
- `find`: search for files
- `-name "*.mp4"`: videos only

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `web` / `prosody` keep restarting | Create the `storage` folders (step 5.1) |
| Port 5222 refused | Add `ports` under `prosody` (step 5.2) |
| "You have been disconnected" | Set the real IP in `PUBLIC_URL` |
| Stuck on "Join meeting" (`not-authorized`) | Reset Prosody data (below) |
| Recording fails: "call page" timeout | Set `IGNORE_CERTIFICATE_ERRORS` (steps 6.2 and 6.3) |

**Reset Prosody data** (Jitsi server):

```bash
docker compose down
mv ~/.jitsi-meet-cfg/storage/prosody ~/.jitsi-meet-cfg/storage/prosody.old
mkdir ~/.jitsi-meet-cfg/storage/prosody
docker compose up -d
```
- `down`: remove containers
- `mv`: rename the old data as a backup
- `mkdir`: create an empty folder
- `up -d`: start again
