# Linux Guide: MiniAiLive ID Recognition + Liveness API

How to set up a fresh Linux machine, get the machine code, activate the license and run the API.

**Contents**

1. [Requirements](#1-requirements)
2. [Choose how to run it](#2-choose-how-to-run-it)
3. [Prepare the project](#3-prepare-the-project)
4. [Method A: Docker](#4-method-a-docker)
5. [Method B: Direct install](#5-method-b-direct-install)
6. [Get the machine code](#6-get-the-machine-code)
7. [Activate the license](#7-activate-the-license)
8. [Use the API](#8-use-the-api)
9. [Test page (optional)](#9-test-page-optional)
10. [Everyday commands](#10-everyday-commands)
11. [Security](#11-security)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| CPU | 64-bit Intel/AMD, 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Free disk | 4 GB | 8 GB |

No GPU is needed. The commands in this guide are for Ubuntu and Debian.

## 2. Choose how to run it

Check your system:

```bash
uname -m                    # must print x86_64
ldd --version | head -1     # shows the glibc version
```

| Your glibc version | Typical system | Use |
| ------------------ | -------------- | --- |
| Below 2.38 | Ubuntu 20.04, Ubuntu 22.04, Debian 12 | **Method A: Docker** |
| 2.38 or higher | Ubuntu 24.04, Debian 13 | Method A or Method B |

> Do not upgrade glibc by hand. It can break the whole system.

Choose the method **before** you request a license. The machine code may differ between Docker and a direct install, and the license works only with the code it was issued for.

## 3. Prepare the project

The commands below assume this project folder. Change the path if yours is different.

```bash
cd ~/Documents/ID-Document-Recognition-LivenessDetection-Linux
```

The engine files come separately from MiniAiLive. Put all of them directly in `lib/cpu/`, with no subfolder. Check the three main files:

```bash
ls lib/cpu/libMiniAiIDSDK.so lib/cpu/libminiai-eng.so lib/cpu/miniai_idsdk.dat
```

All three names must be listed. If you see `No such file or directory`, add the missing files before you continue. Windows `.dll` files do not work on Linux.

## 4. Method A: Docker

### 4.1 Install Docker (once)

```bash
sudo apt update
sudo apt install -y curl
curl -fsSL https://get.docker.com | sudo sh
sudo docker compose version
```

The last command must print a version number.

### 4.2 Build and start the API

Run this in the project folder:

```bash
touch license.txt
sudo docker compose up -d --build
```

Create `license.txt` before the first start, as shown. The first build takes a while.

### 4.3 Check that it runs

```bash
curl http://127.0.0.1:8082/api/health
```

Expected answer:

```json
{"status": "ok", "code": 0, "message": "OK", "data": {"product": "MiniAiLive IDSDK", "version": "1.0.0"}}
```

If the connection is refused, wait a minute and try again. Then go to [step 6](#6-get-the-machine-code).

## 5. Method B: Direct install

Only for glibc 2.38 or higher.

### 5.1 Install the system packages (once)

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip curl libpcsclite1 psmisc
```

### 5.2 Install the Python packages (once)

Run this in the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 5.3 Start the API

```bash
python3 app.py
```

The API prints the machine code and asks for a license key. If you have no key yet, press **Enter** to skip. The API then starts without a license.

Keep this terminal open. Open a second terminal and check:

```bash
curl http://127.0.0.1:8082/api/health
```

To stop the API, press `Ctrl+C` in the first terminal.

### 5.4 Start automatically at boot (optional)

Do this after the license is activated. Stop the API with `Ctrl+C`, then run this in the project folder, as your normal user:

```bash
sudo tee /etc/systemd/system/idsdk.service > /dev/null <<EOF
[Unit]
Description=MiniAiLive ID API
After=network.target

[Service]
User=$USER
WorkingDirectory=$PWD
Environment=MINIAI_NO_LICENSE_PROMPT=1
ExecStart=$PWD/.venv/bin/python app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now idsdk
sudo systemctl status idsdk --no-pager
```

The status must show `active (running)`.

## 6. Get the machine code

With the API running:

```bash
curl http://127.0.0.1:8082/api/machine_code
```

Example answer:

```json
{"status": "ok", "code": 0, "message": "OK", "data": {"machine_code": "MAIMC.eyJyZXYi..."}}
```

Copy the whole code, starting with `MAIMC.`, without the quotes. It is one long line.

Send it to MiniAiLive:

- Email: info@miniai.live
- WhatsApp: +1 916 270 2374
- Telegram: @MiniAiLive

Also tell them which license level you need:

| License level | What it unlocks |
| ------------- | --------------- |
| Recognition | Reading the document: text, MRZ, barcode |
| Liveness | Checking that the document is real and physical |
| Recognition + Liveness | Everything |

You receive a license key that starts with `MAI1.`.

> The key works only on this machine. Reinstalling Linux or moving to another computer changes the machine code, so you need a new key.

## 7. Activate the license

With the API running, put your key in this command:

```bash
curl -X POST http://127.0.0.1:8082/api/activate --data-binary "MAI1.your_key_here"
```

A successful answer contains `"activated": true`. The key is saved in `license.txt`, so you activate only once.

Check the license:

```bash
curl http://127.0.0.1:8082/api/license_status
```

Look for `"licensed": true`. `levelName` shows what is unlocked.

### Other way: use the file

Put the key on one line in `license.txt` in the project folder, then restart the API:

- Docker: `sudo docker compose restart`
- Direct install: press `Ctrl+C` and run `python3 app.py` again
- Direct install with the boot service: `sudo systemctl restart idsdk`

## 8. Use the API

Base address: `http://127.0.0.1:8082`

| Method | Route | License | What it does |
| ------ | ----- | ------- | ------------ |
| GET | `/api/health` | No | Checks that the API is running |
| GET | `/api/machine_code` | No | Shows the machine code |
| GET | `/api/license_status` | No | Shows the license |
| POST | `/api/activate` | No | Activates a key |
| POST | `/api/check_id` | Recognition | Reads the document |
| POST | `/api/check_id_liveness` | Liveness | Checks that the document is real |
| POST | `/api/check_mrz` | Recognition | Reads only the MRZ and barcode |
| POST | `/api/check_id_full` | Both | Reads and checks in one request |

### Scan a sample

```bash
curl -F "image=@assets/examples/samples/document(2)_front.png" \
     -F "image2=@assets/examples/samples/document(2)_back.png" \
     http://127.0.0.1:8082/api/check_id_full -o result.json
```

The answer is large because it includes cropped images, so this saves it to `result.json`.

### Scan your own document

```bash
curl -F "image=@front.jpg" -F "image2=@back.jpg" \
     http://127.0.0.1:8082/api/check_id_full -o result.json
```

`image` is the front. `image2` is the back and is optional, but send it when the document has one.

### Call it from Python

Needs the `requests` package (`pip install requests` in a virtual environment).

```python
import requests

API = "http://127.0.0.1:8082"

with open("front.jpg", "rb") as f:
    r = requests.post(f"{API}/api/check_id_full", files={"image": f}, timeout=60)

body = r.json()
if body["status"] != "ok":
    raise RuntimeError(body["message"])

doc = body["data"]
print("Document:", doc.get("documentName"))
print("Number:", doc.get("ocr", {}).get("documentNumber"))
print("Liveness:", doc.get("authenticity", {}).get("label"))
```

`DOCUMENTATION.md` lists every option and result field.

## 9. Test page (optional)

A web page for testing with your own images. The API must already be running and activated.

In a second terminal, in the project folder:

```bash
sudo apt install -y python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-demo.txt
python3 demo
```

Open **http://127.0.0.1:9082** in your browser. Press `Ctrl+C` in the terminal to stop it.

## 10. Everyday commands

Run these in the project folder.

| Action | Docker | Direct install | Boot service (5.4) |
| ------ | ------ | -------------- | ------------------ |
| Start | `sudo docker compose start` | `source .venv/bin/activate`, then `python3 app.py` | `sudo systemctl start idsdk` |
| Stop | `sudo docker compose stop` | `Ctrl+C` | `sudo systemctl stop idsdk` |
| Restart | `sudo docker compose restart` | Stop, then start | `sudo systemctl restart idsdk` |
| Logs | `sudo docker compose logs --tail 50` | Shown in the terminal | `sudo journalctl -u idsdk -n 50` |

With Docker, the API starts again after a reboot unless you stopped it yourself.

If you change the files in `lib/cpu/` or the Python code while using Docker, rebuild:

```bash
sudo docker compose up -d --build
```

## 11. Security

The API has **no login**. By default, any computer that can reach port 8082 can use it. Unless other computers need it, limit it to this machine.

**Docker:** in `docker-compose.yml`, change

```yaml
      - "8082:8082"
```

to

```yaml
      - "127.0.0.1:8082:8082"
```

then run `sudo docker compose up -d`.

**Direct install:** start it with

```bash
MINIAI_BIND_HOST=127.0.0.1 python3 app.py
```

For the boot service, add `Environment=MINIAI_BIND_HOST=127.0.0.1` under `[Service]` in `/etc/systemd/system/idsdk.service`, then run `sudo systemctl daemon-reload` and `sudo systemctl restart idsdk`.

If other computers do need the API, put it behind a reverse proxy with HTTPS and a login. The test page on port 9082 is also open to the network, so run it only while testing.

## 12. Troubleshooting

### Installation and startup

| Problem | Fix |
| ------- | --- |
| `version 'GLIBC_2.38' not found` | Your Linux is too old for a direct install. Use [Docker](#4-method-a-docker) or Ubuntu 24.04. |
| `missing .../libMiniAiIDSDK.so` | The engine files are not in `lib/cpu/`. See [step 3](#3-prepare-the-project). |
| Docker build stops at `COPY lib` or `test -f ./lib/cpu/...` | Same cause: engine files are missing from `lib/cpu/`. |
| `externally-managed-environment` | Run `source .venv/bin/activate` before `pip install`. |
| `No module named 'flask'` | Run `source .venv/bin/activate`, then `pip install -r requirements.txt`. |
| `permission denied` from Docker | Put `sudo` before the command. |
| `Connection refused` | The API is not running or still starting. Wait a minute, then check the logs. |
| `Address already in use` / `port is already allocated` | Port 8082 is taken. Find the program with `sudo ss -ltnp \| grep 8082` and stop it. |
| `SDK init failed` | Check free memory (`free -h`) and shared memory (`df -h /dev/shm`). The engine unpacks about 600 MB into `/dev/shm`. |

### License

| Message | Fix |
| ------- | --- |
| `LICENSE_INVALID_FORMAT` | The key is incomplete. Copy the whole `MAI1.` line. |
| `LICENSE_INVALID_SIGNATURE` | The key was changed or is not from MiniAiLive. Copy it again. |
| `LICENSE_MACHINE_MISMATCH` | The key is for another machine code. Send MiniAiLive this machine's code. |
| `LICENSE_WRONG_PRODUCT` | The key is for another MiniAiLive product. |
| `LICENSE_EXPIRED` | Ask MiniAiLive for a renewal. |
| `LICENSE_CLOCK_TAMPER` | The system date was set back. Correct the date and time. |
| `Device or resource busy` when activating in Docker | The key was probably rejected. See below. |

To see the real reason for a rejected key in Docker, put the correct key in `license.txt`, restart, and read the status and logs:

```bash
sudo docker compose restart
curl http://127.0.0.1:8082/api/license_status
sudo docker compose logs --tail 50
```

If it is still not licensed, compare the current machine code with the one you sent to MiniAiLive.

### Scanning

| Problem | Fix |
| ------- | --- |
| `No image` | Check the file path and keep the `@` before it: `-F "image=@front.jpg"`. |
| `code` is 0 but no document name | No document was recognized. Use a sharp, well-lit photo that shows the whole document. |
| Fields or liveness are empty | Your license level does not include them, or you called a route that does not return them. |
