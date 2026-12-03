# Panduan RS01: Memasang Rust dan Program Pertama

## Bab 2 · Memasang Rust

Windows: buka https://rustup.rs, unduh `rustup-init.exe`, jalankan, lalu tekan Enter untuk
pemasangan bawaan. Kalau pemasang menawarkan alat build C++ dari Microsoft, pilih pilihan pertama.

Linux dan macOS:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Tutup terminal, buka terminal baru, lalu periksa:

```bash
rustc --version
cargo --version
```

Di VS Code, pasang ekstensi **rust-analyzer**.

## Bab 3 · Proyek pertama dengan Cargo

```bash
cargo new kabar-kelas
cd kabar-kelas
cargo run
cargo check
```

Isi `src/main.rs` ada di cabang ini.

## Bab 4 · Membangun file biner

```bash
cargo build --release
./target/release/kabar-kelas        # Linux dan macOS
.\target\release\kabar-kelas.exe    # Windows
```
