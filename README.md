# blocklist-adguard

Salinan daftar blokir TrustPositif dalam bentuk teks biasa (satu domain per baris), supaya bisa dipakai langsung sebagai blocklist URL di AdGuard Home.

Sumber: [alsyundawy/TrustPositif](https://github.com/alsyundawy/TrustPositif), rilis `auto-release-20261122161843` (22 Nov 2026), lisensi MIT (lihat `LICENSE`). Di repo asal, daftar lengkapnya hanya tersedia sebagai `.7z`, yang tidak bisa dibaca AdGuard. Di sini isinya diekstrak tanpa diubah.

| File | Isi | Domain |
|---|---|---|
| `trustpositif_complete_v2_part1.txt` | TrustPositif lengkap, bagian 1 | 3.204.328 |
| `trustpositif_complete_v2_part2.txt` | TrustPositif lengkap, bagian 2 | 3.204.328 |
| `gambling_indonesia_domainonly.txt` | Judi online Indonesia | 1.574.784 |
| `porn_v2.txt` | Pornografi (`alsyundawy_porn_v2.txt`) | 516.757 |
| `fake_malware_v2.txt` | Penipuan dan malware (`alsyundawy_fake_malware_v2.txt`) | 75.127 |

`alsyundawy_blacklist_complete_v2.txt` (110 MB, 6.408.656 domain, SHA-256 `b12a816362a7f7f4b3964d855b7cbbd4884268eedc645e76d2debf08f799c638`) dipecah dua karena GitHub menolak file di atas 100 MB. Pakai **kedua** bagian. Kalau digabung lagi, isinya sama persis dengan file aslinya.

## Alamat untuk AdGuard Home

```
https://raw.githubusercontent.com/elkhanif/blocklist-adguard/main/trustpositif_complete_v2_part1.txt
https://raw.githubusercontent.com/elkhanif/blocklist-adguard/main/trustpositif_complete_v2_part2.txt
https://raw.githubusercontent.com/elkhanif/blocklist-adguard/main/gambling_indonesia_domainonly.txt
https://raw.githubusercontent.com/elkhanif/blocklist-adguard/main/porn_v2.txt
https://raw.githubusercontent.com/elkhanif/blocklist-adguard/main/fake_malware_v2.txt
```

## Pembaruan

Daftar ini tidak diperbarui otomatis. Isinya tetap versi 22 Nov 2026 sampai repo ini diisi ulang dari rilis yang lebih baru.
