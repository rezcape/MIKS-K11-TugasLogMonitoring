# Panduan Penulisan Laporan PoC Wazuh Mini SOC

Dokumen ini berisi penjelasan dari setiap *screenshot* dan *log* yang ada di dalam folder `assets` ini. Teman yang bertugas membuat laporan bisa menggunakan panduan ini untuk menjelaskan skenario demonstrasi di dalam dokumen akhir.

---

## Daftar Lampiran Screenshot

### 1. `01_Status_Manager.png`
**Penjelasan:** Menunjukkan bahwa otak utama dari sistem (Wazuh Manager) telah berhasil diinstal dan berjalan normal (`active (running)`) di Virtual Machine Azure.

### 2. `02_Status_Agent_Terhubung.png`
**Penjelasan:** Tangkapan layar dari Dashboard Wazuh yang membuktikan bahwa Agent 01 (Penyerang) dan Agent 02 (Korban) telah sukses didaftarkan dan berstatus `Active`, yang berarti Manager siap memantau aktivitas keduanya.

### 3. `03_Konfigurasi_Rule_DDoS.png`
**Penjelasan:** Bukti penambahan *Custom Rule* (ID `100004` dengan Level ancaman tertinggi, yaitu `12`) pada file `local_rules.xml`. Aturan ini dibuat khusus agar Wazuh bisa mendeteksi kata kunci peringatan dari *firewall*.

### 4. `04_Terminal_Korban_iptables.png`
**Penjelasan:** Tampilan *Virtual Machine* korban (Agent 02) yang sedang memasang perangkap *firewall* (menggunakan `iptables`) untuk membatasi paket *SYN* maksimal 50/detik. Paket yang berlebih akan ditandai dengan teks `FIREWALL_DDOS_ALERT: `. Sebuah server web palsu (Python HTTP) juga dijalankan sebagai pancingan.

### 5. `05_Terminal_Penyerang_hping3.png`
**Penjelasan:** Tampilan *Virtual Machine* penyerang (Agent 01) yang melancarkan serangan *SYN Flood DDoS* menggunakan *tools* `hping3` dengan target IP korban.

### 6. `06_Grafik_Alert_Level12.png`
**Penjelasan:** Bukti paling krusial! Menunjukkan grafik berwarna merah (Level 12) yang melesat naik di Dashboard Wazuh pada saat penyerangan terjadi. Ini membuktikan bahwa sistem keamanan berhasil mendeteksi anomali volume lalu lintas jaringan.

### 7. `07_Detail_Log_Serangan.png`
**Penjelasan:** Rincian dari *alert* Level 12 di Dashboard. Menampilkan bahwa *rule* 100004 terpicu dengan deskripsi `Massive SYN Flood Traffic Detected by Network Firewall`.

---

## Catatan Penting Mengenai File Log
File log teks mentah (*raw log*) disertakan di dalam `Log_BuktiDDoS.txt`. Log ini merupakan rekaman yang disimpan langsung oleh mesin server dan dapat dilampirkan sebagai bukti forensik digital di laporan.
