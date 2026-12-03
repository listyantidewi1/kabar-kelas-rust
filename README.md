# Kabar Kelas: Belajar Rust untuk Pemula

Kode untuk seri video **Belajar Rust untuk Pemula** di kanal YouTube @iTeachSWE.
Sepanjang seri, kita membangun satu aplikasi bernama **Kabar Kelas**, tempat menulis kabar
singkat untuk grup kelas. Aplikasinya tumbuh dari program terminal kecil menjadi API web.

Tidak perlu pengalaman bahasa lain. Kalau kamu pernah memakai Python, PHP, atau JavaScript,
video akan menunjukkan padanannya di kotak kecil.

## Cara memakai repo ini

Setiap episode punya satu cabang (branch) yang berisi kode persis seperti di akhir video,
ditambah `PANDUAN.md` berisi semua perintah terminal per bab.

| Episode | Cabang | Isi |
| --- | --- | --- |
| RS01 | [rs01](../../tree/rs01) | Memasang Rust, `cargo new`, program pertama |
| RS02 | [rs02](../../tree/rs02) | Variabel, tipe data, `mut`, fungsi |
| RS03 | [rs03](../../tree/rs03) | Ownership: pemilik data, move, clone |

Cabang episode berikutnya ditambahkan saat videonya terbit.

Mengambil kode satu episode:

```bash
git clone --branch rs03 https://github.com/listyantidewi1/kabar-kelas-rust.git
cd kabar-kelas-rust
cargo run
```

Versi Rust dikunci di `rust-toolchain.toml` (Rust 1.100.1), jadi `rustup` akan memasang versi
yang sama dengan di video secara otomatis.
