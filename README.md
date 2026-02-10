# belajar-openclaw

Repository untuk belajar OpenCLAW (IPC, but it's your phone).

> ⚠️ **Token Security Note**: Token di README ini AMAN karena gateway hanya bind ke loopback (127.0.0.1 / localhost). Lihat section [🔐 Keamanan Token](#-keamanan-token) untuk detail.

## 🚀 Quick Start untuk User Baru

### Step 1: Install OpenCLAW CLI
```bash
npm install -g openclaw
```

### Step 2: Setup & Generate Token
Jalankan interactive setup wizard:
```bash
openclaw onboard
```
atau jika sudah punya config, skip ke step 3.

### Step 3: Start Gateway
```bash
# Opsi A: Jalankan gateway (paling simple)
openclaw gateway --port 18789

# Opsi B: Dengan token explicit (jika sudah tahu tokennya)
openclaw gateway --port 18789 --token "YOUR_TOKEN_HERE"

# Opsi C: Jalankan sebagai background service
openclaw daemon start
```

### Step 4: Akses Dashboard
Buka di browser:
```
http://127.0.0.1:18789/
```

Jika gateway butuh token, lihat di terminal output atau:
```bash
openclaw config get gateway.auth.token
```

---

## 🦞 OpenCLAW Control UI Access

### Cara Mengakses Dashboard

#### Untuk User yang Sudah Ada Token (Dari belajar-openclaw repo ini):
```
http://127.0.0.1:18789/#token=974b021814d7e42028dd72f644cfd4ff278939394f8744fd
```

Atau copy token dari config:
```bash
# Lihat token yang ada
openclaw config get gateway.auth.token

# Paste ke dashboard tanpa token di URL:
http://127.0.0.1:18789/
# Kemudian masukkan token di Control UI Settings
```

#### Untuk User Baru (First Time Setup):
1. Jalankan `openclaw onboard` untuk setup awal
2. Sistem akan auto-generate token
3. Cari token di terminal output atau:
   ```bash
   openclaw config get gateway.auth.token
   ```
4. Akses dashboard dengan token:
   ```
   http://127.0.0.1:18789/#token=<YOUR_TOKEN>
   ```

### Cara Menjalankan Gateway

#### Prerequisites
- Node.js 24+ (sudah terinstall)
- OpenCLAW CLI: `npm install -g openclaw`

#### Jalankan Gateway

**Opsi 1: Simple Start (Recommended untuk User Baru)**
```bash
openclaw gateway --port 18789
```
→ Gateway akan auto-detect config dan start. Token akan ditampilkan di terminal.

**Opsi 2: Dengan Token Explicit (Jika sudah tahu tokennya)**
```bash
openclaw gateway --port 18789 --token "974b021814d7e42028dd72f644cfd4ff278939394f8744fd"
```
→ Langsung start dengan token yang sudah ada.

**Opsi 3: Jalankan sebagai Background Service (Systemd)**
```bash
# Setup sebagai systemd service
openclaw daemon install

# Start service
openclaw daemon start

# Stop service
openclaw daemon stop
```
→ Gateway akan auto-start dan berjalan di background.

**Opsi 4: Jalankan Interactive Setup (First Time)**
```bash
openclaw onboard
```
→ Interactive wizard untuk setup lengkap dengan generate token baru.

#### Comparison: Pilih Opsi Mana?

| Use Case | Opsi | Command | Pros | Cons |
|----------|------|---------|------|------|
| **User baru / pertama kali** | 1 atau 4 | `openclaw gateway --port 18789`<br/>atau<br/>`openclaw onboard` | Simple, auto-detect | Butuh lihat output terminal |
| **Sudah ada config/token** | 2 | `openclaw gateway --port 18789 --token "..."` | Explicit, clear | Harus copy-paste token |
| **Ingin background service** | 3 | `openclaw daemon start` | Auto-start, persistent | Lebih kompleks setup |
| **Trial pertama kali** | 4 | `openclaw onboard` | Interactive, full setup | Memakan waktu |

#### Check Status
```bash
# Cek apakah gateway berjalan
ss -ltn | grep 18789

# Cek status daemon
openclaw daemon status

# Lihat token yang sedang digunakan
openclaw config get gateway.auth.token
```

### Remote Access (via SSH Tunnel)

Jika akses dari komputer lain:
```bash
# Di komputer lokal:
ssh -N -L 18789:127.0.0.1:18789 user@codespace-host

# Kemudian buka di browser:
http://localhost:18789/#token=974b021814d7e42028dd72f644cfd4ff278939394f8744fd
```

### Troubleshooting

**Error: "gateway token mismatch"**
- Pastikan menggunakan token yang sama di URL dan config
- Token yang benar: `974b021814d7e42028dd72f644cfd4ff278939394f8744fd`
- Update config: `openclaw config set gateway.auth.token "974b021814d7e42028dd72f644cfd4ff278939394f8744fd"`

**Port 18789 sudah dipakai**
```bash
# Gunakan port berbeda
openclaw gateway --port 19789 --token "974b021814d7e42028dd72f644cfd4ff278939394f8744fd"

# Atau force kill yang pakai port tersebut
openclaw gateway --port 18789 --force
```

**Gateway tidak respond**
```bash
# Kill semua proses openclaw
pkill -9 -f "openclaw"

# Jalankan ulang
openclaw gateway --port 18789 --token "974b021814d7e42028dd72f644cfd4ff278939394f8744fd"
```

## 🔐 Keamanan Token

### Apakah Token Ini Aman?

**PENTING: Token ini HANYA berlaku di local machine (127.0.0.1) saja!**

#### Status Keamanan Saat Ini:
✅ **AMAN** - Gateway dikonfigurasi dengan:
- `"bind": "loopback"` → Hanya bisa diakses dari mesin ini sendiri (127.0.0.1 / localhost)
- `"mode": "local"` → Mode lokal, tidak exposed ke jaringan publik
- Token hanya bisa digunakan untuk authentication lokal

#### Risiko Jika Token Di-expose:
- **Rendah** jika tetap di loopback binding
  - Orang lain di jaringan yang sama TIDAK bisa akses via IP address
  - Hanya bisa diakses dari lokal (127.0.0.1)

- **Tinggi** jika gateway di-bind ke `0.0.0.0` atau IP address publik
  - Siapa saja bisa akses OpenCLAW Control UI
  - Bisa kontrol phone/device kamu remotely

### Rekomendasi Keamanan:

#### 1. Jangan expose token publik JIKA:
- Kamu bind gateway ke `0.0.0.0` atau IP publik
- Menggunakan `--bind 0.0.0.0` atau menghilangkan binding restriction

#### 2. AMAN untuk expose JIKA tetap di loopback:
- Binding tetap `"bind": "loopback"` ✅
- Hanya akses lokal atau via SSH tunnel
- Token bisa di-hardcode di README (seperti sekarang)

#### 3. Jika ingin remote access AMAN:
```bash
# Option 1: Gunakan SSH tunnel (RECOMMENDED)
ssh -N -L 18789:127.0.0.1:18789 user@codespace-host
# Akses dari lokal: http://localhost:18789/#token=...

# Option 2: Gunakan Tailscale (jika enabled)
openclaw config set gateway.tailscale.mode "on"
# Akses via Tailscale network (private VPN)

# Option 3: Ganti token dengan yang lebih kuat jika exposed
openclaw config set gateway.auth.token "$(openssl rand -hex 32)"
```

#### 4. Visualisasi Keamanan:

**Skenario 1: AMAN ✅ (Konfigurasi Sekarang)**
```
┌─────────────────────────────────────────┐
│   Lokal Machine (127.0.0.1)             │
├─────────────────────────────────────────┤
│  Browser → http://127.0.0.1:18789 ✅    │
│  Auth: Token 974b0218...                │
│                                          │
│  Binding: loopback only                 │
│  Access: HANYA dari mesin ini           │
└─────────────────────────────────────────┘
             ↓
  Internet/Network Lain: ❌ TIDAK BISA
  (Protected by loopback binding)
```

**Skenario 2: BERBAHAYA ❌ (Jangan seperti ini)**
```
┌──────────────────────────────────────────┐
│   Server (0.0.0.0 / Public IP)           │
├──────────────────────────────────────────┤
│  openclaw gateway --bind 0.0.0.0 ❌      │
│  Auth: Token 974b0218...                 │
│                                           │
│  Siapa saja di Internet: ❌ BISA AKSES   │
│  Bahaya: Full control phone kamu!        │
└──────────────────────────────────────────┘
```

#### 4. Jangan lakukan ini:
```bash
# ❌ BERBAHAYA - expose ke internet
openclaw gateway --port 18789 --bind 0.0.0.0 --token "..."

# ❌ BERBAHAYA - matikan auth sama sekali di jaringan publik
openclaw config set gateway.auth.mode "none"
```

### Kesimpulan:
Token yang sekarang di README ini **AMAN** selama:
1. ✅ Gateway tetap bind ke loopback (127.0.0.1)
2. ✅ Tidak di-forward ke port publik tanpa proteksi
3. ✅ Hanya diakses lokal atau via SSH tunnel

Jika kamu perlu ganti token:
```bash
openclaw config set gateway.auth.token "$(openssl rand -hex 32)"
openclaw daemon restart
```

## Dokumentasi

- [OpenCLAW Gateway Docs](https://docs.openclaw.ai/gateway/remote)
- [Control UI Docs](https://docs.openclaw.ai/web/control-ui)
- [OpenCLAW Troubleshooting](https://docs.openclaw.ai/troubleshooting)                    