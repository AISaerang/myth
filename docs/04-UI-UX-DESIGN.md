# 04 — UI/UX Design

## Principles
Mobile-first, ringkas, Bahasa Indonesia konsisten, status memakai teks + warna, tidak mengandalkan warna saja, minim tabel lebar, accessible forms, loading/empty/error states.

## Navigation
Admin: Dashboard, Event Brief, Lagu, Batch, Personel & Akses, Tasks/Blockers, Rehearsal, Equipment & Teknis, Decisions/Notes, Settings.  
User: Beranda, Lagu Saya, Batch (read-only), Task Saya, Rehearsal, Materi/Drive, Profil & Password.
Observer (Pantau): Dashboard pantau, Event Brief, Lagu (semua publish), Batch (read-only), Tasks & Usulan, Rehearsal, Equipment & Teknis, Profil & Password. Tanpa Personel & Akses, Broadcast, Keputusan, dan semua form admin.

## Login page
Brand, username, password, tombol Masuk, error generik, instruksi hubungi admin. Tidak ada sign-up. Jangan simpan password di localStorage.

## Admin dashboard
- Header nama event, tanggal/status konfirmasi, lokasi.
- Summary: total lagu, lagu perlu perhatian, progres batch, overdue task, blocker teknis, rehearsal berikutnya.
- Needs attention list.
- Song readiness.
- Upcoming rehearsals.
- Latest updates.
- Technical checklist.

Angka dashboard harus dapat diklik menuju data yang perlu ditindaklanjuti.

## User dashboard
- Event dan rehearsal berikutnya.
- Lagu yang ditugaskan.
- Task aktif.
- Materi terbaru.
- Tombol cepat Update progres.
Jangan tampilkan kontak pribadi personel lain.

## Song list/detail
Song list menampilkan judul, fungsi liturgi, key, BPM, batch, status, penugasan, updated date. Mobile memakai cards.

Song detail:
1. Overview.
2. Musical direction: groove, dynamics, intro, structure, ending, transitions.
3. Assigned personnel/instruments.
4. Materials and active version.
5. Practice progress.
6. Catatan Part: daftar lengkap dengan filter status/bagian/POV penulis; catatan section umum tampil di sisi lirik pada desktop dan ditumpuk setelah chart di mobile. Catatan bertarget tampil sebagai callout ringkas di atas section. Composer berada di disclosure per-section agar chart tetap ringkas; semua catatan juga tersedia dalam daftar, dengan balasan, edit/hapus sesuai izin, dan status selesai.
7. Version history.
8. Tasks/issues.
9. Decision notes.

Materi aktif harus mudah dikenali; versi lama ditandai superseded/archive.

Chord viewer: setiap suku kata/sel chart memiliki tiga lane vertikal dengan urutan tetap Chord → Notasi → Lirik. Lane yang tidak dipakai pada suatu mode tidak ditampilkan; mode Lirik hanya memuat lirik, Lirik + Notasi memuat notasi di atas lirik, Lirik + Chord memuat chord di atas lirik, dan Detail memuat ketiga lane. Chord lead-sheet dan not angka pada sel yang sama tidak pernah dirender berdampingan dalam satu lane. Sel membungkus ke baris berikutnya sebagai satu unit di dalam lebar layar, tanpa scroll horizontal; ukuran dan pemenggalan menyesuaikan skala teks 80–200%. Baris not angka yang diikuti lirik membentuk satu couplet dan dipetakan per kolom, sehingga chord, nada, dan suku kata tetap sejajar; tanda hubung antar-suku kata tetap digambar dan tidak menciptakan celah mid-word. Bila jumlah not lebih banyak daripada suku kata, kelebihan not menjadi melisma: suku kata terakhir ditahan dan lane lirik menggambar garis extender, bukan mengulang teks. Tanda birama `|` tetap berada di antara birama pada urutan aslinya, tidak dipindahkan ke ujung baris. Tanda tahan not (`-`) digambar sekali oleh notasi, tidak digandakan oleh lane lain. Couplet yang benar-benar tidak bisa dipetakan (mis. not jauh lebih sedikit daripada suku kata) menampilkan lirik sebagai blok penuh di bawah notasi, bukan sebaris di kanannya. Pilihan mode disimpan per perangkat dengan default Detail. Bagian instrumental pada mode Lirik menampilkan label seksi diikuti `(instrumental)` dan menyembunyikan baris notasi/chord. Komentar `#` pada Detail tampil sebagai tag ringkas pada baris notasi, bukan baris penuh yang menggandakan tinggi. Kotak catatan "Semua personel" hanya muncul bila ada catatan umum. Admin dapat mengedit chart aktif langsung (konten basis C) atau menambah versi baru dari nada asal lain.
Kata lirik dipisah menjadi suku kata Indonesia untuk couplet notasi; kata tetap mempertahankan spasi dan chord trailing ditempatkan dalam lane akhir kata. Tombol chart memakai token tema sehingga tetap terbaca pada tema terang maupun gelap.

Mode panggung: halaman lagu selalu membuka tampilan normal penuh dengan control bar sticky dan dapat diciutkan (mode, skala teks, tema, penyederhanaan, transpose, POV instrumen); tombol "Mode panggung" adalah kontrol paling kiri dan berada di luar area kontrol yang bisa digulir pada ponsel. Pada toolbar desktop sticky, tombol itu juga ditempatkan paling kiri sebelum "Sembunyikan kontrol"; tidak ada tombol duplikat pada baris POV. Auto-scroll "Gulir otomatis"/"Jeda gulir" dan kontrol kecepatan yang terlihat tersedia pada bar normal maupun Mode panggung. Perubahan kecepatan langsung berlaku pada frame berikutnya tanpa memindahkan posisi dan kecepatan dipersist per lagu; jeda lalu lanjut mempertahankan posisi. Tidak ada pemilih seksi mengambang di tampilan normal. Mode panggung hanya dibuka lewat tombol "Mode panggung", dimulai pada seksi aktif terakhir, lalu menampilkan chart layar penuh dengan pemilih seksi, lompat prev/next, keyboard navigation, auto-scroll, dan kontrol stage. Tombol "Keluar panggung" paling kiri pada toolbar stage, atau Escape, menutup mode panggung, menghentikan auto-scroll, lalu mengembalikan posisi normal pada seksi aktif stage. Pada ponsel, tombol keluar juga dipin paling kiri di luar area toolbar yang bisa digulir. Preferensi bersama tetap tersimpan di perangkat.

Baris not angka — biasanya di bagian Intro — dirender sebagai notasi CSS (bukan teks mentah dan bukan font khusus) di preview master bagian, tampilan aransemen, chart lagu, dan halaman latihan. Angka 1–7 dan 0 seukuran baris lirik (`text-sm`, `leading-6`); garis birama memakai karakter `|` setinggi angka. Oktaf atas `'` menjadi titik di atas angka; oktaf bawah `,` atau titik di depan (`.6`, `..6`) menjadi titik di bawah — beberapa tanda berarti beberapa titik. `#4` digambar dengan garis `/` menembus angka (naik ke kanan), `b7` dengan garis `\`. `[5 6]` satu garis horizontal di atas kelompok, `[[5 6 5 6]]` dua garis, `(5 6)` busur di atas. `/` dan `//` di belakang nada tetap garis bawah; `-` perpanjangan. Kunci tetap di kolom editor karena tanda yang dilipat tidak menggeser kolom. Baris nada sedikit lebih tinggi dari satu baris lirik agar titik dan garis tidak terpotong di ponsel. Transpose menggeser kunci saja; angka (do = 1) tidak berubah. Bila chart berisi not angka, rumus nada (cth. `C + 2 = D`) tampil sekali di kontrol transpose chart itu, bukan di tiap bagian dan bukan di kartu intro terpisah. Intro diedit sebagai bagian master bertipe Intro dan heading-nya tampil "Intro". Chart lama tanpa `{Intro}` yang isinya hanya not angka tidak lagi jatuh ke label "Bagian n" (yang CSS `uppercase` menampilkan sebagai BAGIAN 1).

Chord editor: semua form edit chord (bagian di `/songs/[id]/chart`, chart aktif, dan tambah chart baru) memakai editor berformat "kunci di atas lirik" — tiap baris lirik punya baris chord di atasnya, posisi digeser pakai spasi, sehingga editing mirip tampilan final (termasuk chord tepat di pemisah suku kata, cth. `ha-[D]ti-ku`). Tempel dari internet dapat dalam format ini maupun ChordPro `[bracket]` dan dideteksi otomatis. Toggle "Teks ChordPro" tersedia untuk editing sintaks mentah. Nilai yang dikirim ke server tetap ChordPro — konversi over-under ⇄ ChordPro terjadi di klien; format tersimpan di database tidak berubah (basis C).

Bar chord instrumental menerima `|` untuk batas birama, `.` untuk ketukan kosong/tahan, `.X` untuk chord antisipasi, `Am-Bb` untuk dua chord dalam satu ketukan, dan `%` untuk mengulang birama sebelumnya (khusus MYTH). Tanda `-` pada not angka tetap berarti nada ditahan, bukan tanda ulang.

Aransemen lagu: halaman `/songs/[id]/chart` berisi master bagian (Verse/Chorus/Bridge/Intro/Interlude dan lainnya) serta pembangun banyak aransemen bernama yang dapat dipakai ulang per lagu. `ChartArrangement.isActive` adalah aransemen default lagu; setiap EventSong dapat memilih aransemen berbeda. Data instrumen dan tab peran milik aransemen. Editor bagian memakai editor "kunci di atas lirik" + preview akhir real-time; urutan bagian bisa diulang, dipindah, dihapus, dan diberi label tampil. Tab peran bersifat opsional dan hanya ditampilkan bila memiliki konten. Chart lama tetap tersedia sebagai fallback/riwayat dan bisa diimpor otomatis untuk direview admin.

## Practice status
Pilihan: Belum mulai; Sedang dipelajari; Sudah mencoba dengan referensi; Perlu bantuan; Siap untuk rehearsal. Catatan opsional, timestamp otomatis. User hanya mengubah status sendiri.

## Batch page
Admin dan EVENT_ADMIN dalam mode Edit melihat nama, release date, target review, lagu, progress, jumlah personel yang update, blocker, serta kontrol pengelolaan. MEMBER, OBSERVER, dan pengelola dalam mode Preview atau pada event tertutup mendapat tampilan read-only berisi batch non-arsip yang memiliki lagu publish dan belum diarsipkan. Draft, lagu arsip, filter arsip, dan kontrol mutasi tidak ditampilkan. Informasi transisi medley tersimpan ditampilkan sebagai teks; badge lagu tetap mengikuti urutan seluruh item batch agar sama dengan urutan pengelola.

## Rehearsal page
Tipe, tanggal/jam, lokasi/link, agenda, lagu, attendance, catatan, keputusan, action items. Status: scheduled/completed/cancelled/rescheduled.

## Equipment page
Checklist mobile: item, kategori, PIC, sumber/pemilik, status, due date, notes. Filter belum dicek, butuh konfirmasi, blocked, tested.

## People & Access
Tambah/edit personel, username, role, skill, assignment, deactivate, reset password. Form buat akun dan reset sudah terisi password sementara default (`DEFAULT_TEMP_PASSWORD`, fallback `1234567890ais`); admin boleh mengubah atau mengosongkannya agar sistem menghasilkan password acak. Pesan japri di Broadcast memakai password default yang sama dan tetap punya link undangan unik per orang. Password sementara hanya terlihat sekali; admin tidak dapat melihat password lama. Setiap input password (login, ganti password, buat/reset akun) punya tombol tampilkan/sembunyikan. Password baru minimal 1 karakter (kosong ditolak).

## Design system
Gunakan Button, Input, Select, Badge, Card, Dialog, Tabs, Table, Alert, Toast, Skeleton, Empty State. Status: green ready/done; amber in progress/review; red blocked/overdue; gray draft/not checked. Pastikan kontras baik, focus state terlihat, target sentuh cukup besar.

## Responsive/accessibility
Shell memakai lebar penuh hingga batas 1536px dengan padding responsif. Header aplikasi tunggal tetap sticky dengan latar solid; pada mobile navigasi dan kontrol akun/event berada dalam drawer yang offset-nya mengikuti tinggi header nyata (`--app-header-h`), sedangkan desktop menampilkan seluruh tautan tanpa strip scroll horizontal — tautan yang jarang dipakai masuk menu "Lainnya". Halaman lagu menampilkan sheet (not angka/chord) lebih dulu di mobile, lalu ringkasan/progres/catatan; di desktop chart dan ringkasan tetap dua kolom. Baris chart yang lebar hanya menggeser di dalam blok sheet, tidak pernah membuat halaman atau header bergeser ke samping.

Label input, keyboard navigation, semantik HTML, focus state, tidak wajib drag-and-drop, uji mobile/tablet/desktop. Target sentuh minimal 44px; drawer dapat ditutup dengan Escape, backdrop, tautan, atau perubahan route. Error harus membantu tanpa menampilkan stack trace.
