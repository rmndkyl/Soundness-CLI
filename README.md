# 🧪 Soundness Testnet Registration Guide

## 🌐 Official Website

🔗 [https://soundness.xyz/](https://soundness.xyz/)

➡️ **Step 0:** Submit your email on the website to get started.

---

## ✅ Step 1: Install Dependencies & Generate Your Key

### 🔧 System Update

```bash
sudo apt update && sudo apt upgrade -y
```

### ⚙️ Install Soundness CLI Installer

```bash
curl -sSL https://raw.githubusercontent.com/soundnesslabs/soundness-layer/main/soundnessup/install | bash
```

### 🦀 Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh
```

Ketik `1` lalu tekan **Enter** jika diminta.

### 🔄 Load Environment (for Bash)

```bash
source ~/.bashrc
```

### 🔧 Install & Update Soundness CLI

```bash
soundnessup install
soundnessup update
```

### 🔑 Generate Key

```bash
soundness-cli generate-key --name my-key
```

Simpan baik-baik **public key** dan **mnemonic phrase** yang muncul.

### 🔍 Cek Key & Seedphrase

```bash
soundness-cli list-keys
```

---

## 🎮 Step 2: Play the Game

1. Buka **Discord Soundness**: [https://discord.gg/soundnesslabs](https://discord.gg/soundnesslabs)
2. Masuk ke channel `#game-arena`
3. Ketik salah satu game command seperti:

   ```
   /8queens
   /tictactoe
   ```
4. Mainkan gamenya hingga **menang**
5. Kamu akan menerima **proof** berupa:

   * File bukti (proof file)
   * Atau **Walrus Blob ID** (kode unik sebagai bukti menang)

---

## 🚀 Step 3: Submit Your Proof to Soundness

Gunakan perintah ini untuk submit:

```bash
soundness-cli send \
--proof-file <your-proof-blob-id> \
--game <game-name> \
--key-name <your-key-name> \
--proving-system ligetron \
--payload '<json-payload>'
```

### 📝 Penjelasan Argumen:

* `--proof-file` : ID dari proof atau path file proof kamu
* `--game` : Nama game (contoh: `8queens` atau `tictactoe`)
* `--key-name` : Nama key yang kamu buat
* `--proving-system` : Gunakan `ligetron` untuk game saat ini
* `--payload` : String JSON dari data bukti game (didapat saat menang)

---

## 🧰 Tambahan: Submit Proof dengan Cara Lain

### 1. 🔄 Kirim Proof dengan File Lokal

```bash
soundness-cli send --proof-file path/to/proof.proof --elf-file path/to/program.elf --key-name my-key
```

### 2. ☁️ Kirim Proof dari Walrus Storage

```bash
soundness-cli send --proof-file <proof-walrus-blob-id> --elf-file <elf-walrus-blob-id> --key-name my-key
```

### 3. 🔀 Kombinasi File Lokal & Walrus Blob

```bash
# Proof dari file, ELF dari Walrus
soundness-cli send --proof-file path/to/proof.proof --elf-file <walrus-blob-id> --key-name my-key

# Proof dari Walrus, ELF dari file lokal
soundness-cli send --proof-file <walrus-blob-id> --elf-file path/to/program.elf --key-name my-key
```

### 4. 🧠 Ganti Proving System (Opsional)

```bash
soundness-cli send \
--proof-file <path-or-blob-id> \
--elf-file <path-or-blob-id> \
--key-name my-key \
--proving-system <sp1 | ligetron | risc0>
```

> ✅ Proving system yang tersedia: `sp1`, `ligetron`, `risc0`
> Semua permintaan akan ditandatangani menggunakan key pair yang kamu buat.

---

## 📌 Final Step

* 💾 Simpan seed phrase dan public key kamu dengan aman!
* 💬 Gabung Discord: [https://discord.gg/soundnesslabs](https://discord.gg/soundnesslabs)
* 🚀 Akses cockpit di channel 🐬│soundness-cockpit, lalu gunakan command:

  ```
  /access
  ```

  untuk submit **public key** kamu.

✅ **Selesai! Kamu sudah siap eksplorasi testnet Soundness.**

---

## 📚 Referensi

📄 [Tweet Pengumuman Resmi](https://x.com/SoundnessLabs/status/1902389758527152586)

---

Kalau kamu mau, saya juga bisa bantu buatin versi markdown-nya siap copy-paste atau PR langsung ke GitHub.
