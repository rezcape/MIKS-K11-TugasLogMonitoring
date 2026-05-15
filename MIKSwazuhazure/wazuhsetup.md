## Checklist Lengkap per Anggota
### Wazuh + DDoS
| # | Task | Output |
|---|---|---|
| 1 | Install Wazuh all-in-one di Manager | Dashboard aktif di port 443 |
| 2 | Install + enroll Agent 01 & 02 | Status "Active" di dashboard |
| 3 | Konfigurasi custom rules deteksi DDoS | Rule tersimpan di `/var/ossec/` |
| 4 | Pilih & setup tool DDoS (hping3 dll) | Tool siap di VM terpisah/lokal |
| 5 | Eksekusi serangan + verifikasi alert muncul | Alert di dashboard |
| 6 | Kirim log & screenshot ke Teman 2 | Evidence lengkap |

### PoC + Laporan
| # | Task | Output |
|---|---|---|
| 1 | Dokumentasikan arsitektur yang dibangun | Diagram deployment |
| 2 | Capture alert Wazuh saat serangan | Screenshot + log export |
| 3 | Analisis pola traffic anomali | Penjelasan teknis |
| 4 | Tulis laporan PoC lengkap | Dokumen final |

---

## Wazuh + DDoS Setup
### Task 1 — Install Wazuh All-in-One di Manager

SSH ke Manager dulu:
```bash
ssh -i key-wazuh-manager.pem azureuser@<PUBLIC_IP_MANAGER>
```

Lalu jalankan:
```bash
# Update sistem
sudo apt-get update && sudo apt-get upgrade -y

# Download installer
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.7/config.yml

# Edit config — isi private IP Manager
nano config.yml
```

Isi `config.yml` seperti ini:
```yaml
nodes:
  indexer:
    - name: node-1
      ip: "<PRIVATE_IP_MANAGER>"
  server:
    - name: wazuh-1
      ip: "<PRIVATE_IP_MANAGER>"
  dashboard:
    - name: dashboard
      ip: "<PRIVATE_IP_MANAGER>"
```

```bash
# Jalankan instalasi
sudo bash wazuh-install.sh --generate-config-files
sudo bash wazuh-install.sh --wazuh-indexer node-1
sudo bash wazuh-install.sh --start-cluster
sudo bash wazuh-install.sh --wazuh-server wazuh-1
sudo bash wazuh-install.sh --wazuh-dashboard dashboard
```

> Simpan username & password yang muncul di output instalasi — itu untuk login dashboard.

Akses dashboard di: `https://<PUBLIC_IP_MANAGER>`

---

### Task 2 — Install + Enroll Agent 01 & 02

Jalankan di **masing-masing VM agent**:
```bash
# Tambah Wazuh repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg \
  --import && chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt-get update

# Install agent versi 4.7 (Harus sama dengan versi Manager)
VERSION=$(apt-cache madison wazuh-agent | grep 4.7 | head -1 | awk '{print $3}')
sudo apt-get install wazuh-agent=$VERSION -y

# Minta kunci otentikasi ke Manager dengan nama unik (misal: agent-server-01)
sudo /var/ossec/bin/agent-auth -m <PRIVATE_IP_MANAGER> -A agent-server-01

# Masukkan IP Manager ke dalam konfigurasi Agent
sudo sed -i 's/MANAGER_IP/<PRIVATE_IP_MANAGER>/g' /var/ossec/etc/ossec.conf

# Start agent
sudo systemctl enable wazuh-agent
sudo systemctl restart wazuh-agent
```

Verifikasi di Manager:
```bash
sudo /var/ossec/bin/agent_control -l
# Harus muncul: agent-server-01 → Active
#               agent-server-02 → Active
```

---

### Task 3 — Konfigurasi Custom Rules Deteksi DDoS

Di VM Manager, tambahkan rule baru:
```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Tambahkan:
```xml
<group name="ddos,attack">

  <!-- Deteksi SYN Flood -->
  <rule id="100001" level="12">
    <if_group>syslog</if_group>
    <match>SYN flood</match>
    <description>Possible SYN Flood DDoS attack detected</description>
    <mitre>
      <id>T1498</id>
    </mitre>
  </rule>

  <!-- Deteksi banyak koneksi dari satu IP -->
  <rule id="100002" level="12">
    <if_group>syslog</if_group>
    <match>possible SYN flooding</match>
    <description>SYN flooding detected on port</description>
  </rule>

  <!-- Deteksi UDP Flood -->
  <rule id="100003" level="12">
    <if_group>syslog</if_group>
    <match>UDP flood</match>
    <description>Possible UDP Flood DDoS attack detected</description>
  </rule>

  <!-- Deteksi Volume Trafik DDoS dari Firewall (iptables) -->
  <rule id="100004" level="12">
    <if_group>syslog</if_group>
    <match>FIREWALL_DDOS_ALERT:</match>
    <description>Massive SYN Flood Traffic Detected by Network Firewall</description>
  </rule>

</group>
```

Aktifkan log kernel untuk deteksi:
```bash
sudo nano /var/ossec/etc/ossec.conf
```

Tambahkan di dalam `<ossec_config>`:
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/kern.log</location>
</localfile>
```

Restart Wazuh (SANGAT PENTING agar rule aktif):
```bash
sudo systemctl restart wazuh-manager
```

---

### Task 4 — Setup Penyerang & Korban

Di VM **Agent 01 (Sebagai Penyerang)**, install tool DDoS:
```bash
sudo apt-get install hping3 -y
```

Di VM **Agent 02 (Sebagai Korban)**, siapkan perangkap firewall dan buka port 80:
```bash
# 1. Pasang jebakan Firewall untuk mencatat trafik SYN yang berlebihan (Limit 50 log/detik agar VM aman)
sudo iptables -A INPUT -p tcp --syn --dport 80 -m limit --limit 50/s -j LOG --log-prefix "FIREWALL_DDOS_ALERT: "

# 2. Jalankan web server bohongan (biarkan terminal ini menggantung selama diserang)
sudo python3 -m http.server 80
```

---

### Task 5 — Eksekusi Serangan

Dari VM agent yang jadi attacker, serang VM agent satunya:

```bash
# SYN Flood
sudo hping3 -S --flood -V -p 80 <PRIVATE_IP_TARGET>

# UDP Flood
sudo hping3 --udp --flood -p 80 <PRIVATE_IP_TARGET>

# ICMP Flood
sudo hping3 --icmp --flood <PRIVATE_IP_TARGET>
```

> Serang antar VM internal saja — jangan arahkan ke IP publik atau internet.

Sambil serangan berjalan, pantau alert di dashboard Wazuh:
```
Dashboard → Security Events → filter level >= 10
```

---

### Task 6 — Kirim Evidence ke Teman 2

Export log dari Manager:
```bash
# Lihat alert real-time
sudo tail -f /var/ossec/logs/alerts/alerts.json

# Copy alert hari ini
sudo cat /var/ossec/logs/alerts/alerts.log | grep -A5 "DDoS\|flood\|hping"
```

Yang dikirim ke Teman 2:
- Screenshot dashboard saat alert muncul
- File `alerts.json` atau `alerts.log`
- Catat: waktu mulai serangan, jenis serangan, jumlah alert yang muncul