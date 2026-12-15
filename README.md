# ⛏️ VERUSCOIN - Verus Coin Mining for Android / Termux

Verus Coin (VRSC) CPU Mining package for **Android / Termux**.

* **Created by:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE

---

## 📌 PROJECT INFO

* **Project:** VERUSC
* **Version:** 2.2
* **Algorithm:** VerusHash
* **Platform:** Android / Termux
* **Interface:** Terminal Menu
* **Language:** Indonesian / English

---

## ✨ KEY CAPABILITIES

* Dependency & miner setup
* First-time verification & configuration storage
* VRSC wallet, worker name, pool preset & custom pool configuration
* CPU core allocation control
* User/device info & live VRSC price check (USD / IDR)
* Bilingual interface (ID / EN)
* Auto-run & auto-start mining on Termux launch

---

## 📥 DOWNLOAD TERMUX

* **Termux:** https://sfile.co/qs62rLpT8d4

---

## 📦 INSTALLATION & FIRST RUN

* **Step 1 — Update Termux:**

    yes | pkg update && yes | pkg upgrade -y

* **Step 2 — Install Required Packages:**

    pkg install git curl clang nano -y

* **Step 3 — Clone Repository & Enter Directory:**

    git clone https://github.com/andiprasetyooo923-commits/VERUSCOIN.git && cd VERUSCOIN

* **Step 4 — Set Execute Permission & Launch:**

    chmod +x verus
    ./verus

* **First-Run Setup:**
  * Complete verification & enter verification code
  * Input VRSC wallet address, worker name, and pool selection

---

## 🚀 MANUAL RUN

    cd ~/VERUSCOIN && chmod +x verus && ./verus

---

## ⚡ AUTO-RUN ON TERMUX STARTUP

* **Enable Auto-Run (run once after completing first-run setup):**

    chmod +x ~/VERUSCOIN/verus

    cat << 'EOF' > ~/.bashrc
    if [ -z "$VERUS_AUTO" ]; then
      export VERUS_AUTO=1
      cd ~/VERUSCOIN && ./verus auto
    fi
    EOF

    source ~/.bashrc

* Restart Termux completely to apply.
* **Disable Auto-Run:**

    nano ~/.bashrc

  *(Remove the auto-run lines, save, and restart Termux).*

---

## 🎛️ MENU OVERVIEW

    1. MULAI MINING
    2. UBAH WALLET + WORKER + POOL PRESET
    3. TAMBAH MANUAL POOL
    4. UBAH INTI CORE CPU
    5. TAMPIL INFO USER
    6. HARGA VERUS (COINGECKO)
    7. UBAH BAHASA (ID / EN)
    8. KELUAR

* **1:** Start mining with saved settings
* **2:** Configure wallet, worker, and pool preset (Luckpool Asia / Vipor Asia)
* **3:** Set custom pool (`stratum+tcp://` or `stratum+ssl://`)
* **4:** Set CPU thread/core count
* **5:** View user, device, and active config info
* **6:** Check VRSC price (USD / IDR & 24h change)
* **7:** Switch language (ID / EN)
* **8:** Exit

---

## 🌐 DEFAULT POOLS & PATHS

* **Luckpool Asia:** `stratum+tcp://ap.luckpool.net:3960`
* **Vipor Asia:** `stratum+tcp://sg.vipor.net:5040`
* **Data Directory:** `~/primo_miner/`
* **Config File:** `~/primo_miner/config.json`
* **Session File:** `~/primo_miner/.verus_session`

---

## 🛑 STOP & NOTES

* **Stop Miner:** Press `CTRL + C`
* **Restart Miner:**

    cd ~/VERUSCOIN && ./verus

* **Operational Checkpoints:**
  * Adjust CPU cores according to device thermal limits
  * Maintain stable internet access
  * Monitor battery temperature during continuous operation

---

## 📜 LICENSE, DONATION & DEVELOPER

* **License:** Subject to third-party component licenses
* **VRSC Donation Wallet:** `RRDjJvaLV67QT3Aopp3w1ty8bf2Zdjf8et`
* **Developer:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE
