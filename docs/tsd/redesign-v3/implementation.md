# Hosterm v3: spesifikasi implementasi lokal

## Otorisasi dan batas

MEKL: "ok cocok, implementasi aja dulu". Mandat t_45def4ea mencabut larangan implementasi pada brief desain lama. Sumber visual adalah tujuh screen final di `docs/UX/design-v3/screens/` dan `tokens.css`. Artefak desain tetap utuh. Otorisasi mencakup implementasi lokal, tanpa staging, commit, push, tag, bump versi atau publikasi.

Windows tetap target utama. Dekorasi jendela mengikuti platform, tanpa traffic-light macOS palsu. Ukuran uji: 1440×900, default 1100×720, minimum 760×480. Tidak ada perubahan Tauri window config, backend, IPC, OAuth, keyring, auth SSH/SFTP, signing atau filesystem semantics.

## Baseline terukur

HEAD dan local tracking origin/main: `5fc410672365e66402defe0dbb2bed140d03c720`. Tidak ada fetch remote.

- `cargo test --manifest-path src-tauri/Cargo.toml --lib`: exit 0, 262 passed, 0 failed.
- `npm run build`: exit 0.
- `node qa-reports/headless-smoke.mjs`: exit 0, 545/545 passed, CSP check lulus.
- Snapshot operator: 164/164 hash file cocok; ZIP integrity PASS.
- Playwright 1.63.0 dipasang sementara dengan `--no-save --package-lock=false`. Hash package-lock tetap `d708c73bb7687a8e8c614ebb6588c54ccbe52d8e9e9ed1a218314e9c6e4e5297`.

Bukti: `qa-reports/evidence/t_45def4ea/baseline-{cargo,build,smoke}.log` dan `baseline-audit.json`. Angka ini baseline sebelum edit, bukan hasil akhir implementasi.

## Keputusan migrasi

Dusk memakai surfaces v3: page `#0d0d0d`, panel `#141414`, raised `#1a1a1a`, terminal `#0a0a0a`. Text utama `#f2f2f2`, metadata/label `#8a8a8a`; `#6a6a6a` hanya disabled/inert. Semantic selection biru mengikuti token desain. Primary dan focus personal tetap mengikuti picker accent tersimpan, termasuk default amber. Ini deviasi terencana dari aksen biru mock: read_settings tidak membedakan fresh defaults dari nilai default yang sengaja disimpan. Jangan remap accent secara tersembunyi atau auto-save preferences.

Preset Slate, Ink, Light dan custom accent tetap tersedia. Ubah hanya Dusk surfaces pada palette; layout v3 berlaku lintas preset, warna Light tetap Light. Contrast gate memakai nilai aktual preset dan custom accent; jangan mempertahankan assert Dusk lama yang bertentangan dengan token baru. Invariant keamanan lain tetap berlaku.

Fresh profile expanded: total sidebar 250px, termasuk rail 48px dan panel 202px; divider tidak menambah total. Nilai `hosterm.panel-collapsed='1'` tetap collapsed, kini rail 48px; nilai kosong, missing atau invalid berarti expanded. Gate UIUX t_832cd6f6 PASS sebelum source edit. `sb-width` tetap berarti lebar panel lama: saved 248px menghasilkan total 296px. Parse seluruh string numerik finite; blank/non-numeric/nonfinite memakai default, tanpa `parseInt` parsial. Clamp total saat layout ke `[250, min(552, viewportWidth - 360)]` pada viewport produk. Jangan menulis storage saat startup, collapse atau resize window; persist lebar hanya setelah resize pengguna selesai. Nilai tersimpan tetap utuh saat viewport mengecil lalu membesar.

## Mapping screen ke aplikasi

| Screen | Sumber perilaku/data | Batas |
|---|---|---|
| 01 shell expanded | Host config yang sudah dimuat; sessions/splitSessions; nav existing; terminal xterm | Tidak memasukkan host, prompt, cwd atau statistik mock. Header cwd tidak ditampilkan bila state aplikasi tidak memilikinya. |
| 02 rail collapsed | Aksi nav/Tools existing dan preference collapse | Rail 48px tetap terlihat. Trigger dan panel/popover dekat pada sumbu x dan y; fokus dan Escape diuji. |
| 03 SFTP dua pane | sftpSessions, local/remote listings, transfer existing | Scroll pane dan transfer tetap nyata. Tidak menambah probe throughput/remote status. |
| 04 Settings/AI | read/write settings dan AI saved/draft existing | X/Escape/scrim discard; Done save fail-closed; Test saved store only; remote OFF default; protocol explicit. |
| 05 approval | Proposal/approval lifecycle existing | Exact command bytes, revoke, proposal-only dan tombol Run once primary/Always allow secondary tetap. |
| 06 Fleet Run | Adapter frontend baru di atas `fleet_start`, `fleet_stop` dan tiga event backend existing; audit t_a2ca0fd3 menyatakan kontrak cukup | Awaiting result/output received lalu terminal status, tanpa running count atau durasi per-host. `elapsed_ms` hanya summary run. Rerun/Copy proposed tetap disabled/hilang. |
| 07 empty first run | Empty host/session state existing, Add host/raw config actions | Tampilan jujur; tidak membuat koneksi atau network saat render. |

Keys, Ansible, snippets, editor, account, backup/restore, raw config tetap dapat dibuka. Host counts dari state; running hanya PTY hidup, error hanya evidence error existing. Jangan mengartikan output stderr sebagai kegagalan koneksi.

## Kontrak adapter Fleet

Audit `qa-reports/evidence/t_45def4ea/fleet-contract-security.md` mengunci payload snake_case nested dan argumen `fleet_stop` camelCase `runId`. Source backend cocok hash audit saat manager memeriksa ulang. Tidak ada backend/IPC baru.

- Draft konfirmasi dibekukan: text bytes persis, mode, aliases unik dengan urutan stabil, timeout integer 5..600 dan concurrency integer 1..20. Default 60/5. Batas input 2,097,152 UTF-8 bytes. Script file memakai size check dan fatal UTF-8 decode; binary ditolak. Dialog menampilkan target lengkap, exact command atau metadata file, skip/reason yang diketahui, warning sudo dan ForwardAgent dari DTO existing. Backend plan tetap otoritatif.
- UUID dibuat frontend. Await ketiga listener sebelum Start. Gagal subscribe berarti nol Start dan cleanup listener parsial. Tangani output/host/summary sebelum response tanpa menimpa state terminal saat plan datang. All-skipped `finished:true` diselesaikan dari response tanpa menunggu event. Stale generation ditolak; dedupe alias/seq dan urutkan per-host.
- Retensi display gabungan stdout+stderr maksimum 65,536 UTF-8 bytes per host, termasuk buffer reorder dan stderr tail. Pangkas bagian tertua tanpa membelah code point; tidak ada transcript penuh kedua dalam DOM/state. Label truncated berasal dari trim display atau flag backend. Counter byte mentah tetap dari event/final totals. Smoke wajib non-ASCII dan out-of-order.
- Stop ack bukan completion. Start-pending Stop/close intent dikirim lagi setelah response bila diperlukan; finalisasi dan cleanup idempoten. Close aktif memerlukan konfirmasi Stop, lalu cleanup. Error Stop tetap terlihat. Stop/timeout membunuh SSH lokal; proses remote dapat terus berjalan. Tidak ada klaim replay/resume setelah reload atau event hilang.

Drift pre-existing untuk nano: helper sidecar membaca seluruh file ke String sebelum memilih keys; read error menjadi set kosong. Argv hanya menambah BatchMode=yes, sehingga host-key policy mengikuti config pengguna, bukan StrictHostKeyChecking=yes universal. Batas run_id 64 tidak ditegakkan backend. Jangan memperbaiki backend/policy diam-diam atau mengklaim fail-closed universal. Wiki `hosterm-delivery.md:66` masih menyebut hostkey fail-closed tanpa kualifikasi; live audit ini lebih tepat. Ini temuan preflight, bukan final SEC CLEAN atau waiver baru.

## Unit dan ownership

Manager menulis hanya dokumen baru `docs/tsd/redesign-v3/` dan evidence miliknya. Semua source writer serial di canonical checkout. Setiap unit frontend mendapat allowed files, baseline hash dan acceptance terpisah di kartu. `src/main.ts`, `src/styles.css`, `index.html`, palette dan smoke tidak boleh punya dua writer bersamaan.

1. UIUX preflight t_832cd6f6: mapping/interaksi read-only sebelum source edit.
2. Security preflight t_a2ca0fd3: kontrak Fleet read-only, tanpa build/smoke bersamaan.
3. Frontend serial: shell/palette/navigation `t_dedd6ecc`, workspace/SFTP/Settings/approval `t_e9d0aec9`, Fleet `t_145a523f`. Fleet juga bergantung audit kontrak `t_a2ca0fd3`.
4. UIUX fidelity `t_a87af993` sesudah implementasi. Screenshot harus dari dist aplikasi, dengan fixture uji netral.
5. QA independen `t_595ba5ce` lalu security independen `t_6a528eb7` atas hash final yang sama. Build/cargo/smoke berat serial. Must-fix kembali ke owner dan diuji ulang.
6. Epic manager tetap belum selesai. Manager memakai dependency handoff pada epic yang sama agar dispatcher melanjutkan pengawasan setelah gate saat ini selesai; tidak membuat follow-up untuk dirinya atau menganggap komentar pada epic done sebagai wake-up. Setelah seluruh unit dan review beres, manager mengagregasi evidence dan request-review ke default/nano. Fan-out belum berarti implementasi selesai.

## Pemeriksaan shell dan stage berikut

Unit shell `t_dedd6ecc` selesai fase implementasi. Manager memeriksa diff lima source, hash source dan lockfile, sembilan hash screenshot, log build/cargo/smoke, serta input protected. `manager-shell-audit.py` exit 0: 159 file protected dari 164 record baseline cocok, index diff hash cocok handoff, log mencatat smoke 587/587 dan cargo 262 passed/0 failed. `git diff --check` exit 0. Bukti ada di `qa-reports/evidence/t_45def4ea/manager-shell-audit.json`. Ini pemeriksaan artefak dan log; manager tidak mengulang test berat saat V3-2 memegang slot.

V3-2 `t_e9d0aec9` selesai fase implementasi. Manager membaca diff empat file dan log recovery951; `manager-surfaces-audit.py` exit 0 mencocokkan empat hash source, palette shell, 161 record protected, 18 screenshot recovery, sepuluh output shell, lockfile dan index diff. Log asli mencatat build selesai, cargo 262 passed/0 failed dan canonical 607/607 tanpa ABORT. Bukti: `qa-reports/evidence/t_45def4ea/manager-surfaces-audit.json`. Pemeriksaan ini tidak mengulang test berat dan belum menjadi verdict final independen.

SFTP kini clone template statis dengan host title melalui textContent. Settings mempertahankan modal shipped dan kontrol di luar mock; approval mempertahankan inline proposal card serta lifecycle existing, tanpa modal kedua. Ini deviasi mapping screen 04/05 yang harus dinilai UIUX final. Screenshot minimum 760 memperlihatkan path/tab terpotong dan isi Settings melampaui area scroll; footer Done tetap terlihat. UIUX wajib membuktikan field bawah dapat dicapai lewat scroll/fokus, serta membedakan truncation display dari kontrol yang tidak dapat dipakai. Screenshot sendiri tidak membuktikan interaksi.

Fleet `t_145a523f` selesai fase implementasi. Manager membaca diff empat file dan raw logs recovery954; `manager-fleet-audit.py` exit 0 mencocokkan empat hash source, palette, 161 record protected, enam screenshot Fleet, 18 screenshot surfaces, sepuluh output shell, lockfile dan index diff. Sebanyak 540 ekspresi static check lama tetap verbatim. Log asli mencatat build selesai, cargo 262 passed/0 failed dan canonical 662/662 tanpa ABORT; check records mencatat CSP nol. Bukti: `qa-reports/evidence/t_45def4ea/manager-fleet-audit.json`. Test berat tidak diulang manager. Percobaan vision screenshot Fleet minimum760 timeout; ini bukan bukti visual PASS.

Adapter Fleet memakai template statis dan kontrak backend existing. Script UTF-8 dari file mempertahankan CRLF sampai backend menormalisasi; perubahan textarea membatalkan salinan file. Retensi gabungan dibatasi 65,536 UTF-8 bytes dan 512 chunks per host. UIUX final `t_a87af993` selesai dengan MUST_FIX F1/F2. QA pre-repair `t_595ba5ce` selesai dengan tambahan QA-F3. Frontend repair `t_6d160265` selesai fase implementasi dan UIUX recheck `t_0ad15e73` PASS F1/F2; source kini beku untuk QA post-repair `t_4c27bc42`. Acceptance implementasi keseluruhan masih terbuka.

## Repair fidelity dan urutan review

Laporan `qa-reports/evidence/t_45def4ea/uiux-final/report.md` menetapkan dua finding wajib. F1: masing-masing split pane belum memiliki label host/sesi permanen. F2: form setup Fleet tetap dominan sesudah run selesai, sehingga Results berada dekat batas bawah pada default 1100×720. Manager membaca laporan, source split, serta screenshot split760 dan Fleet1100. `manager-uiux-audit.py` exit 0: 123 check probe tanpa kegagalan, 52 hash screenshot cocok dan seluruh alpha 255, 15 hash source/desain/backend/lockfile cocok live, 161 record protected cocok, index tetap. Check probe lulus tidak membatalkan verdict MUST_FIX. Manager tidak mengulang heavy tests; dist tidak dibandingkan live ketika QA sedang build.

Keputusan repair F1: tampilkan label host/sesi aktual pada tiap pane, tetap terlihat sesudah banner koneksi hilang, fokus berpindah dan ukuran pane berubah. Data dari session existing; gunakan textContent atau template statis. Nama panjang boleh terpotong dengan tooltip/nama aksesibel lengkap. Jangan menambah cwd, status koneksi atau metadata tanpa sumber. Pertahankan xterm fit, PTY, divider manual dan cleanup listener.

Keputusan repair F2: sesudah konfirmasi Run eksplisit, ringkas setup menjadi summary target/perintah aktual dan jadikan results/output area utama. Sediakan toggle setup berlabel, keyboard-accessible dan memiliki aria-expanded. Membuka setup tidak menjalankan command dan tidak mengubah snapshot run. Sebelum run, form tetap terbuka. Kegagalan subscribe/Start harus memberi error serta setup yang dapat dibuka dan diedit. Run selesai tetap monitor-first sampai pengguna membuka setup. Stop dan error tetap terlihat saat start pending/aktif. Tidak menambah telemetry running, durasi per-host atau Rerun/Copy.

Urutan serial terkunci: QA correctness/pre-repair `t_595ba5ce`, frontend repair `t_6d160265`, UIUX recheck `t_0ad15e73`, QA post-repair `t_4c27bc42`, lalu security final `t_6a528eb7`. Dependency repair menunggu QA awal selesai agar tidak ada source writer selama build/probe. Security bergantung langsung pada repair dan QA post-repair; hasil QA awal tidak dianggap approval hash baru. Repair mencakup F1, F2, dan QA-F3 dalam empat allowed files. Untuk QA-F3, valid summary yang tersimpan harus difinalisasi dan listener dibersihkan walau response `fleet_start` malformed; error tetap terlihat tanpa retry otomatis atau IPC baru. Repair hanya boleh mengubah `src/main.ts`, `src/styles.css`, `index.html` dan canonical smoke, dengan evidence baru pada foldernya. Palette, backend, accepted design, lima dirty docs dan bukti terdahulu dilindungi. Manager resume melalui dependency QA pada epic yang sama untuk memeriksa handoff dan supervisi unit berikut; aggregate belum selesai.

## QA pre-repair dan QA-F3

QA independen `t_595ba5ce` melaporkan MUST_FIX. Log mencatat build exit 0, cargo 262 passed/0 failed dan canonical 662/662, CSP nol tanpa ABORT. Dua matrix browser masing-masing 123/123; probe tambahan 11/12. QA-F3 terjadi saat terminal host results dan valid summary tiba sebelum response Start yang malformed (`{}`). Branch invalid-response pada kandidat `src/main.ts:4691-4695` langsung return sehingga phase tetap `Preparing / starting`, Start disabled dan tiga listener tertinggal. Summary adalah event terakhir; kasus ini tidak bergantung pada summary-before-host.

Manager membaca report serta branch source tersebut. `manager-qa-prerepair-audit.py` exit 0 memeriksa manifest 223/223, 186 screenshot hash cocok dan alpha 255, 161 protected records, index file/diff cocok, serta empat source hash cocok kandidat QA saat dibaca. Audit membaca 662 PASS records dan satu expected failure QA-F3 dari evidence; tidak mengulang heavy tests. Report SHA-256 `5c0a68f5b517e62d8569a38f60008ecd625fbcec5a5592a3dc1546365d16584a`. Bukti: `qa-reports/evidence/t_45def4ea/manager-qa-prerepair-audit.json`.

Keputusan manager pada repair comments 398/399: QA-F3 wajib masuk unit `t_6d160265`, tanpa backend/IPC baru. Tambahkan regression canonical serta control cases malformed-response lalu valid summary dan early-summary lalu valid response. Evidence QA lama immutable; semua rerun memakai folder baru. UIUX, QA post-repair dan security wajib memeriksa hash repair yang sama. Epic menunggu repair sebelum melanjutkan inspeksi hasil.

## Pemeriksaan repair

Repair `t_6d160265` menambah label tiap split pane dari session aktual, focusin lokal untuk keyboard, serta satu panggilan existing `pty_resize` untuk refit pane kiri. Fleet menyimpan context target/perintah/file dari snapshot konfirmasi, menyembunyikan setup setelah Run dan menyediakan disclosure keyboard. Branch malformed response kini memproses valid summary tersimpan lewat finalisasi existing; error tetap terlihat dan tidak ada retry otomatis. Backend dan nama IPC tetap.

Manager membaca diff empat file serta raw log run-7. `manager-repair-audit.py` exit 0: manifest 380/380, empat source hash dan tiga dist hash cocok live, 51 screenshot cocok dan opaque, 161 record protected, 567 bukti lama dan 119 docs sebelum pembaruan TSD ini tetap. Index file/diff, lockfile dan palette cocok. Seluruh 580 ekspresi check lama tetap verbatim; canonical mencatat 721 PASS, nol FAIL/ABORT, CSP check nol. Log cargo mencatat 262 passed/0 failed; build selesai 575ms dengan warning ukuran chunk existing. Bukti: `qa-reports/evidence/t_45def4ea/manager-repair-audit.json`. Ini audit artefak/log, tanpa heavy rerun atau pengganti verdict independen.

Vision screenshot split760 menunjukkan dua label pane terbaca; screenshot Fleet monitor760 memperlihatkan Show setup, Stop dan output tanpa overlap. UIUX recheck `t_0ad15e73` kini PASS untuk F1/F2. QA post-repair `t_4c27bc42` memegang source freeze dan slot heavy; security menunggu QA. Epic resume setelah QA untuk memeriksa verdict dan merutekan temuan sebelum security.

## UIUX recheck sesudah repair

Laporan `qa-reports/evidence/t_45def4ea/uiux-recheck/report.md` menutup F1 dan F2 berdasarkan browser dan inspeksi piksel pada tiga viewport, kedua sidebar, alias panjang/hostile, transcript kosong, perpindahan fokus, resize dan tab return. Fleet context, disclosure setup, pending Stop serta hasil/output diperiksa; membuka setup tidak menambah invoke. Settings bawah, SFTP80 rows, approval, Tools dan preset/custom accent juga diperiksa.

Raw probe mencatat 205/209 pass dengan empat kegagalan all-tab-center-hit ketika tab berada di luar viewport scroll strip. Followup khusus 25/25 membuktikan focus+Enter, horizontal wheel, full accessible name dan bagian hit-target yang terlihat. Tab title760 tetap hard-clipped tanpa tooltip atau ellipsis aktif; `.tab` memakai `min-width:fit-content`. UIUX mencatatnya nonblocking untuk scope repair. Jangan menyebut title utuh atau tooltip tab tersedia. Label tiap pane sendiri memiliki title dan ellipsis yang benar. Footer tetap tab-owner scoped, bukan pane-focus scoped.

`manager-uiux-recheck-audit.py` exit 0 mencocokkan 101 input hash live di luar dist, termasuk 25 accepted design dan 68 bukti UIUX terdahulu, empat source hash repair, 107 screenshot hash/dimensi/alpha255, 161 record protected, index file/diff, lockfile dan palette. Manager tidak membandingkan dist live selama QA memegang slot build; before/after UIUX dan kecocokan repair diperiksa sebagai bukti historis. Vision split760 serta monitor760 mengonfirmasi identitas pane dan susunan controls tanpa overlap; screenshot tidak membuktikan interaksi. Bukti: `qa-reports/evidence/t_45def4ea/manager-uiux-recheck-audit.json`. Ini audit artefak, tanpa heavy rerun atau verdict QA/security. QA-F3 race dua host dan gates721/cargo262/build tetap menunggu QA post-repair; acceptance agregat belum selesai.


## Agregasi akhir manager

Source candidate beku pada hash repair. UIUX recheck PASS (`t_0ad15e73`) menutup F1/F2; catatan tersisa hanya tab title yang dapat terpotong pada viewport 760 tanpa tooltip atau ellipsis aktif, dengan accessible name, keyboard dan horizontal scroll tetap tersedia. QA post-repair PASS (`t_4c27bc42`) menjalankan build exit 0, cargo 262/262, canonical smoke 721/721, CSP 0, browser 123/123, collapsed 123/123, two-host race 15/15 dan focused 73/73. Security final CLEAN (`t_6a528eb7`) menjalankan ulang cargo 262/262, build exit 0, canonical 721/721, CSP 0 dan focused 21/21 pada hash sama; tidak ada MUST_FIX security.

Preservation audit mencocokkan 161 protected records dari baseline 164, index dan lockfile tetap, lima dirty docs tetap, backend/config/design tidak berubah. Hash source lengkap tercatat pada report QA dan security; manager mencocokkannya dengan file live sebelum handoff.

Batas tetap: Linux/headless tidak membuktikan Windows/WebView2, native window, SSH/SFTP nyata atau OS keyring. Tidak ada staging, commit, push, version bump, tag atau publikasi. Handoff final diteruskan ke nano untuk verifikasi aggregate dan acceptance MEKL.

Canonical smoke tidak diganti probe kecil. Baseline awal 545; shell menaikkan cakupan menjadi 587, surfaces menjadi 607, Fleet menjadi 662 dan repair menjadi 721. Gate berikut wajib mempertahankan 721 checks; jumlah tidak boleh turun. Setiap check lama yang berubah harus punya alasan dan cakupan setara. Cargo minimal 262, build exit 0, CSP violations 0. Gunakan `HOSTERM_V3_EVIDENCE_DIR` dengan folder unit/run masing-masing agar rerun tidak menimpa screenshot dan geometry handoff terdahulu. Gunakan template statis untuk surface baru dan textContent/escaping untuk data hostile.

Browser checks mencakup tiga viewport, preset/custom accent, fresh/persisted state, rail tool reachability, ukuran x/y popover, terminal split/resize/focus, local/remote SFTP scroll/transfer, overlays painted opaque/clickable, keyboard/focus/Escape, AI draft/save/test, approval bytes dan revoke. Bukti screenshots harus opaque. Linux/headless tidak membuktikan Windows/WebView2, native SSH login atau keyring OS; batas itu harus tetap disebut pada handoff.

Lima docs dirty dan seluruh input operator dilindungi. Hash akhir membandingkan baseline per file, mengecualikan hanya source/evidence baru yang memang diizinkan. Jangan menghapus atau merapikan pekerjaan existing.

## Nano review round 1: label `Raw config` terpotong

Nano meminta perubahan pada satu temuan artefak: `#btn-raw` terpotong permanen menjadi "Raw…" di tiga viewport (clientWidth 66, scrollWidth 95) tanpa `title`/`aria-label`, sehingga acceptance B (tanpa text clipping) dan 10 (teks terbaca, kontrol beranotasi) tidak terpenuhi. Reproduksi manager di dist nyata mengonfirmasi angka yang sama dan hanya satu elemen berteks terpotong di rail/panel pada saat host list kosong.

Penyebab: panel v3 disetujui 202px (inner 178px). Dua label ("Raw config" ±97px, "Local" ±57px) plus reload 26px dan dua gap 8px membutuhkan ±199px, jadi satu baris tidak mungkin memuat label utuh; aturan lama `flex: 1 1 0` + `text-overflow: ellipsis` memotong label.

Perbaikan (CSS-only, `src/styles.css`): `.panel-host-controls` menjadi grid dua baris dengan `grid-template-areas: "raw raw" "local reload"`. "Raw config" memakai lebar penuh baris pertama (175px untuk teks 95px, margin aman lintas font Windows), "Local" dan reload berbagi baris kedua. Area grid mengikuti urutan DOM (`btn-raw`, `btn-local`, `btn-reload`) sehingga urutan Tab sama dengan urutan visual; tidak ada `order` atau pemindahan elemen. Label tidak lagi memakai `overflow:hidden`/ellipsis, jadi teks lengkap selalu terlihat tanpa bergantung pada tooltip. Tidak ada dependency, IPC, backend, atau data baru; aksi `#btn-raw` (editor raw config) tetap terpasang pada listener existing.

Deviasi yang dicatat: tinggi footer host naik 56px → 97px (dua baris 33px + gap 8px + padding 22px). Daftar host pada 760x480 masih 297px (±8 baris) dan tidak ada overflow dokumen. Ini konsekuensi langsung dari aturan "tidak ada text clipping" pada panel 202px; alternatif singkatan label ditolak karena teks lengkap harus tetap terbaca tanpa hover.

Regresi dikunci di suite: helper `v3SidebarClips()` menyapu seluruh elemen berteks di `#nav-rail` + `#section-panel` dan gagal bila `scrollWidth > clientWidth + 1` tanpa pemulihan teks lengkap lewat `title`/`aria-label` pada elemen atau ancestor. Empat check baru: tiga viewport (1440x900, 1100x720, 760x480) pada host view dan satu sapuan view keys+ansible pada 1100x720. Pemulihan lewat accessible name sengaja diizinkan hanya untuk data pengguna (mis. alias host panjang yang sudah membawa `aria-label` "Open terminal to …"); label kontrol tetap wajib utuh.

Verifikasi manager: `npm run build` rc0, `cargo test --lib` 262/262, canonical smoke 725/725 (floor 721 + 4 check baru, tanpa FAIL/ABORT, CSP 0), probe independen tiga viewport × host/keys/ansible = 0 elemen terpotong tanpa disclosure, footer 175/175 dan 141/141. Preservation 161/161 record baseline cocok; index, lockfile, palette, backend, config, design dan lima docs dirty tidak berubah. Hash baru: `styles.css f5469d65…`, `headless-smoke.mjs 8283330a…`; `main.ts 6baf6ceb…` dan `index.html 34c94c9a…` tidak berubah dari kandidat yang direview. Bukti: `qa-reports/evidence/t_45def4ea/fix-raw-clip/`.
