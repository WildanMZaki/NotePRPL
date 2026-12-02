# Glosarium Kode SILAPUS

Daftar awalan kode yang dipakai di artefak M01 sampai M12. Kolom "Asal" menunjuk modul atau dokumen tempat kode itu pertama kali dibuat. Pola nomor: `nn` berarti dua digit (01, 02, ...).

## 1. Elemen analisis (isi sistem)

| Kode | Arti | Contoh | Asal |
|---|---|---|---|
| `EE-nn` | External entity pada event table | EE-01 Anggota Perpustakaan | M02 |
| `EV-nn` | Event bisnis (kejadian yang direspons sistem) | EV-04 pengembalian buku | M02, M03 |
| `1`, `2.1`, `3.4` | Nomor proses DFD (Level 0 satu angka, Level 1 pakai titik) | 3.2 Memproses Pengembalian Buku | M03, M04 |
| `D1` s.d. `D3` | Data store DFD | D1 Data Anggota, D2 Data Koleksi, D3 Transaksi Fisik | M03, M04 |
| `BR-nn` | Aturan bisnis (BR-01 s.d. BR-25) | BR-16 denda dibayar lunas sekaligus | M06 |
| `PSPEC-x` | Process specification, nomornya sama dengan nomor proses primitif | PSPEC-3.3 | M06 |
| `DT-n` | Decision table di dalam PSpec | DT-2 pada PSPEC-3.1 | M06 |
| `FUNC-nn` | Fungsi tingkat tinggi produk | FUNC-05 mencatat peminjaman | M09 SRS |
| `REQ-F-nn` | Kebutuhan fungsional | REQ-F-10 pelunasan denda | M09 SRS |
| `SH-nn` | Pemangku kepentingan (stakeholder) yang tidak harus berinteraksi | SH-02 Kepala Perpustakaan | M09, M10 |
| `CON-nn` | Constraint (batasan desain atau kebijakan) | CON-02 email polban.ac.id | M09 SRS |
| `ASM-nn` | Asumsi | ASM-02 parameter mengikuti SOP | M09 SRS |
| `DEP-nn` | Dependensi ke pihak atau sistem lain | DEP-01 akses API Sistem Akademik | M09 SRS |
| `TBD-nn` | Hal yang belum diputuskan (to be determined) | TBD-03 batas rentang laporan | M05, M09 |
| `ACT-nn` | Aktor use case | ACT-04 Sistem Akademik | M10 |
| `UC-nn` | Use case | UC-06 Mencatat Pengembalian Buku | M10 |
| `CC-nn` | Kandidat kelas konseptual beserta keputusannya (kelas, atribut, dipecah, ditolak) | CC-09 Pembayaran denda menjadi atribut Denda | M12 |
| `AS-nn` | Asosiasi antarkelas di model domain | AS-02 Peminjaman mencatat Eksemplar | M12 |

## 2. Hasil review, audit, dan keputusan

| Kode | Arti | Asal |
|---|---|---|
| `PR-nn` | Temuan peer review dari kelompok lain atas DFD | M04 |
| `AI-nn` | Temuan audit internal DFD | M04 |
| `AUD-A-nn` s.d. `AUD-D-nn` | Audit balancing lintas modul. A: event ke context diagram. B: CD ke DFD Level 0 dan Level 1. C: DFD ke kamus data. D: konsistensi dokumen M04 | `AUDIT_BALANCING.md` |
| `VS-nn` | Temuan validasi silang kita atas artefak Kelompok 4 | Validasi silang M04, M05 |
| `X6-Y4-Rnn` | Temuan ETS: kelompok 6 (kita) mereview kelompok 4 | Spreadsheet validasi ETS |
| `X3-Y6-Rnn` | Temuan ETS: kelompok 3 mereview kita | Spreadsheet validasi ETS |
| `IA-nn` | Temuan audit internal baseline terstruktur | M07 InternalAudit |
| `ER-nn` | Temuan review editorial dan teknis SRS v0.1 | M10 (review SRS) |
| `T-nn` | Temuan review mandiri model use case | M10 |
| `RV-nn` | Temuan review mandiri saat draft katalog disusun | M10 |
| `K-nn` | Keputusan pemodelan use case | M10 |
| `WT-nn` | Temuan walkthrough skenario | M11 |
| `OI-nn` | Open issue SRS v0.1 | M09 SRS Lampiran |
| `OI-11-nn` | Open issue dari skenario M11 | M11 |
| `DV-nn` | Temuan validasi model domain lewat penelusuran skenario | M12 |
| `OI-12-nn` | Open issue dari model domain | M12 |
| `U-nn` | Usulan keputusan pemodelan untuk direview kelompok (dokumen internal) | M12 |

## 3. Pengujian

| Kode | Arti | Asal |
|---|---|---|
| `TC-nn` | Kasus uji PSpec, diturunkan dari decision table | M06 |
| `TC-UCnn-nn` | Kondisi uji dari skenario use case. Contoh TC-UC08-03 = UC-08, kondisi ke-3 | M11 |

## 4. Manajemen konfigurasi dan perubahan

| Kode | Arti | Asal |
|---|---|---|
| `EL-nn`, `CD-nn`, `DFD-xx`, `DD-nn`, `TM-nn`, `AUD-nn` | ID configuration item di baseline manifest. EL: event list. CD: context diagram. DFD-00, DFD-01-P2: diagram per level. DD: kamus data. TM: traceability matrix. AUD: laporan audit | M07 BaselineManifest |
| `CHG-nn` | Perubahan dari baseline v1.0 ke v1.1 | M08 Change Log |
| `RV-M0x-nn` | Rekomendasi revisi per modul | `revisions-recommendations/` |
| `BL-xxx-nn` | Item backlog. BL-DFD: diagram. BL-M04: dokumen M04. BL-X: lintas modul. BL-VS: validasi silang | `BACKLOG.md` |

## 5. Nilai data contoh

| Pola | Arti |
|---|---|
| `TRX-yyyymmdd-nnn` | IDTransaksi, contoh TRX-20261019-001 |
| `101202-1` | KodeEksemplar: KodeBuku diikuti nomor eksemplar |

## Kode yang mirip dan sering tertukar

- `RV-nn` (temuan M10) berbeda dengan `RV-M0x-nn` (rekomendasi revisi di folder manajemen).
- `AI-nn` (audit internal M04) berbeda dengan `IA-nn` (audit internal M07).
- `AUD-A-nn` (audit balancing) berbeda dengan `AUD-01` (ID configuration item laporan audit di M07).
- `OI-nn` (SRS v0.1) berbeda dengan `OI-11-nn` (skenario M11).
- `TC-nn` (PSpec M06) berbeda dengan `TC-UCnn-nn` (skenario M11).
- `D1` (data store) bukan `DD-01` (kamus data sebagai configuration item).
- `AS-nn` (asosiasi M12) berbeda dengan `ASM-nn` (asumsi SRS).
- `U-nn` (usulan keputusan M12) berbeda dengan `UC-nn` (use case).
- `DV-nn` (temuan validasi domain M12) bukan `D1` s.d. `D3` (data store).
