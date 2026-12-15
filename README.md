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

```bash
yes | pkg update && yes | pkg upgrade -y
```

* **Step 2 — Install Required Packages:**

```bash
pkg install git curl clang nano -y
```

* **Step 3 — Clone Repository & Enter Directory:**

```bash
git clone [https://github.com/andiprasetyooo923-commits/VERUSCOIN.git](https://github.com/andiprasetyooo923-commits/VERUSCOIN.git) && cd VERUSCOIN
```

* **Step 4 — Set Execute Permission & Launch:**

```bash
chmod +x verus
./verus
```

* **First-Run Setup:**
  * Complete verification & enter verification code
  * Input VRSC wallet address, worker name, and pool selection

---

## 🚀 MANUAL RUN

```bash
cd ~/VERUSCOIN && chmod +x verus && ./verus
```

---

## ⚡ ENABLE AUTO-RUN (OPTIONAL)

*(Complete **First-Run Setup** first before enabling Auto-Run)*

```bash
chmod +x ~/VERUSCOIN/verus

cat << 'EOF' > ~/.bashrc
if [ -z "$VERUS_AUTO" ]; then
  export VERUS_AUTO=1
  cd ~/VERUSCOIN && ./verus auto
fi
EOF

source ~/.bashrc
```

*(Close Termux completely and open it again to verify).*

---

## ❌ DISABLE AUTO-RUN

```bash
nano ~/.bashrc
```

*(Delete the auto-run lines, save with `CTRL + X` → `Y` → `Enter`, then restart Termux).*

---

## 🎛️ MENU OVERVIEW

```bash
1. START MINING
2. CHANGE WALLET + WORKER + POOL PRESET
3. ADD MANUAL POOL
4. CHANGE CPU CORES
5. SHOW USER INFO
6. VERUS PRICE (COINGECKO)
7. CHANGE LANGUAGE (ID / EN)
8. EXIT
```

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

```bash
cd ~/VERUSCOIN && ./verus
```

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
