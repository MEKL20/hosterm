# TSD — Implementasi design v3 (tokens + 7 screen) ke app existing

Status: **implemented di working tree, belum di-commit** (lihat §1.3).
Pemilik dokumen: crew-coding-lead. Sumber visual: `docs/UX/design-v3/` (uiux).
Dokumen ini adalah spesifikasi implementasi yang mengikat: unit berikutnya tidak
boleh mengarang ulang keputusan di sini. Kalau ada yang bertentangan dengan kode,
kode yang salah — kecuali keputusan di §9 secara eksplisit menyatakan deviasi
diterima.

Bedanya dengan `docs/tsd/redesign-v3/implementation.md`: file itu **log eksekusi**
kronologis (unit mana jalan, gate mana PASS, temuan nano), sedangkan dokumen ini
**spesifikasi normatif** (apa yang harus dibangun, dengan file dan anchor mana).
Kalau keduanya berbeda, spesifikasi ini menang; log tetap bukti historis dan tidak
boleh diedit ulang.

---

## 1. Otoritas, sumber kebenaran, baseline

### 1.1 Sumber kebenaran (urutan prioritas)

| # | Artefak | Peran |
|---|---|---|
| 1 | `docs/UX/design-v3/design-brief.md` | Niat desain, aturan kontras, pemetaan field status bar |
| 2 | `docs/UX/design-v3/tokens.css` | Nama + nilai token kanonik (`:root` block) |
| 3 | `docs/UX/design-v3/screens/01..07/*.html` + `.png` | Bentuk visual final per screen (file di repo, **bukan** preview scratch) |
| 4 | `docs/UX/design-v3/tokens.json` | Ekspor openpencil (20 token, prefiks `--color-`); inspeksi saja, **bukan** nama yang dipakai kode |
| 5 | `src/styles.css`, `index.html`, `src/main.ts`, `src/theme-palettes.json` | Struktur, komponen, state existing yang dipetakan |
| 6 | `src-tauri/tauri.conf.json` | Ukuran jendela produk (mengikat, §3) |

`tokens.json` hanya untuk membuka file desain di tooling. Nama yang dipakai kode
adalah nama `tokens.css` **setelah** dipetakan ke variabel shipped (§2.2).

### 1.2 Baseline kode

- HEAD dan `origin/main`: `5fc410672365e66402defe0dbb2bed140d03c720` (v0.18.0).
- Snapshot pembatas: `~/.hermes/cache/scratch/hosterm-v3-implementation-baseline-20261130T233715Z/`
  (`baseline.json`, 164 record, `dirty-tree.zip`, integrity PASS). Dipakai sebagai
  **batas hash**, bukan untuk restore otomatis.
- Working tree memang dirty sebelum pekerjaan v3: 41 rename docs/qa + 5 docs dirty
  (`PRD.md`, `SDD.md`, `STATE.md`, `EPIC-TSD-ai-backend-v1.md`,
  `FEATURE-SPEC-ai-backend-v1.md`) + `docs/README.md`. Semua itu **input
  operator**, bukan milik wave ini (§8.3).

### 1.3 Kandidat implementasi saat ini (working tree, belum commit)

| File | sha256 | Perubahan vs HEAD |
|---|---|---|
| `src/main.ts` | `6baf6ceb02871ebc7f69bda89b4a88a2f133bd2b80999b521eb4a2e75b3c49a3` | +461 / −? (shell, SFTP, Settings, approval, Fleet, empty state) |
| `src/styles.css` | `f5469d655bd56d1e6bd7dfa9b6ea10506494dfc434d56418f8ae1c0a7ebaa015` | +209 / −? (token Dusk v3, rail 48/panel 202, Fleet, empty, grid footer) |
| `index.html` | `34c94c9a1b613bf9353a310c643dd79a5c80837dce657d5207b3be52f83a64db` | +86 (rail tools, empty state, 3 template SFTP/Fleet) |
| `src/theme-palettes.json` | `f1f209f4ea914d95f610147e3dbcd01e5b863e87ab078827108f5625ec6f6486` | Dusk repaint |
| `qa-reports/headless-smoke.mjs` | `8283330aa88856c57e3e88deef53613b5819756e6806128277f69fb27c72f7d5` | 545 → 725 check |

`src-tauri/tauri.conf.json` `38fe36d9…`, `package-lock.json` `d708c73b…`,
`src-tauri/**` **tidak berubah**. Tidak ada dependency baru.

### 1.4 Non-goals (mengikat)

- Nol perubahan backend, IPC, kontrak event, OAuth, keyring, auth SSH/SFTP,
  signing, filesystem semantics, dan nol dependency/framework baru.
- Nol perubahan `tauri.conf.json` (ukuran jendela, CSP, bundle).
- Nol penulisan/pemindahan docs dirty; nol reset/stash/checkout paksa.
- Nol staging massal: setiap commit menyebut path eksplisit (§8.2).

---

## 2. Keputusan (a) — cara adopt `tokens.css` dengan diff terkecil

### 2.1 Prinsip: remap nilai, bukan alias nama

Kode **mempertahankan nama variabel shipped** (`--bg`, `--sidebar`, `--surface`,
`--raised`, `--term`, `--border`, `--hairline`, `--text`, `--dim`, `--faint`,
`--accent*`, `--live`, `--danger`, `--r-*`, `--bar-h`, `--font-*`). Nama v3
(`--bg-page`, `--line-strong`, …) **tidak** ditambahkan sebagai lapisan kedua.

Alasan: 1.708 baris `styles.css` sudah memakai nama shipped; alias ganda berarti
menyentuh setiap aturan (diff besar, risiko regresi kontras) atau menambah blok
`--bg: var(--bg-page)` yang membuat dua sumber nilai untuk satu warna. Remap nilai
= 14 baris `:root` + 3 blok preset, sisanya nol.

**Dilarang** memuat file desain saat runtime:

```css
/* DILARANG di src/styles.css */
@import "../docs/UX/design-v3/tokens.css";
```

`docs/` tidak ada di graf Vite, tidak ikut bundle, dan file itu milik uiux
(berubah tanpa review frontend). Nilai disalin, bukan diimpor.

### 2.2 Tabel mapping token → variabel shipped (Dusk)

| `tokens.css` | Variabel shipped | Nilai Dusk | Konsumen utama (contoh) |
|---|---|---|---|
| `--bg-page` | `--bg` | `#0d0d0d` | `body`, `#panels`, `.fleet-panel`, `.settings-content`, `.cm-editor` |
| `--bg-sidebar` | `--sidebar` | `#141414` | `#nav-rail`, `#section-panel`, `#tabbar`, `#tabs`, `.pane-head`, `.sftp-pane`, `fieldset`, `input` |
| `--bg-raised` | `--surface` **dan** `--raised` | `#1a1a1a` | `button`, `.rail-item:hover`, `.host-item:hover`, `#shell-tools`, `.chip`, `.preset` |
| `--bg-hover` | *(belum ada)* → `--hover` | `#1f1f1f` | ditambahkan di U-V3-6 (§7.3), lihat §9-D3 |
| `--bg-term` | `--term` | `#0a0a0a` | well xterm (`THEME_TERMINAL`), `.fleet-command textarea` |
| `--line` | `--border` | `#262626` | hairline baris, divider pane, border tab bar |
| `--line-strong` | `--hairline` | `#2a2a2a` (opaque; sebelumnya transklusen) | `.avatar`, tepi baris aktif |
| `--text-primary` | `--text` | `#f2f2f2` | teks utama |
| `--text-secondary` | `--dim` | `#8a8a8a` | metadata, label, placeholder |
| `--text-disabled` | `--disabled` (+ `--faint`) | `#6a6a6a` / `#8a8a8a` | `--disabled` hanya kontrol nonaktif; `--faint` = sekunder |
| `--accent-blue` | `--selection` | `#5c9dff` | `.rail-item[aria-current="page"]`, `.tab.active` underline |
| `--accent-blue-soft` | `--selection-soft` | `rgba(92,157,255,.10)` | latar baris rail aktif |
| `--accent-green` | `--live` | `#9dc489` (sage, **bukan** `#6ec177`) | dot live, `.xf-row.ok` |
| `--accent-amber` | `--accent` + `--accent-soft` | `#e2a35c` / `rgba(226,163,92,.12)` | aksi primer, fokus, tab aktif, chip |
| `--accent-red` | `--danger` | `#e07856` (terracotta) | gagal, destruktif |
| `--radius-row` | `--r-md` | `8px` | baris host/rail |
| `--radius-control` | `--r-sm` | `6px` | tombol, input, icon button |
| `--radius-pill` | *(literal `999px`/`50%`)* | — | filter pill, dot |
| `--radius-dialog` | `--r-lg` | `10px` | dialog, popover, drawer |
| `--font-sans` | `--font-ui` | `Inter, "Geist Sans", system-ui, …` | seluruh UI |
| `--font-mono` | `--font-mono` | `"JetBrains Mono", …, monospace` | port, path, isi terminal |
| `--size-title` | literal `20px` | `20px` | `#workspace-empty h1`, `.set-h` |
| `--size-body` | literal `13px` | `13px` | `body` |
| `--size-label` | literal `10px` + `letter-spacing:.12em` + uppercase | `10px` | header seksi/kolom baru |
| `--size-status` | literal `11px` | `11px` | `#status-bar`, metadata baris |
| `--sidebar-w` | `48 + 202` (turunan, bukan satu var) | `250px` | `#nav-rail` + `#section-panel` |
| `--sidebar-collapsed-w` | literal `48px` | `48px` | `#nav-rail` |
| `--titlebar-h` | **tidak dipakai** | — | app tidak punya titlebar; lihat §4.1 |
| `--tabbar-h` | literal `40px` | `40px` | `#tabbar { flex: 0 0 40px }` |
| `--statusbar-h` | `--bar-h` | `24px` | `#status-bar` |

### 2.3 Aturan yang mengikat saat menambah/mengubah style

1. **Hex literal hanya boleh di blok token** (`:root` dan tiga
   `:root[data-theme=…]`). Di luar itu wajib `var(--…)`. Pengecualian yang
   **terdaftar** (jangan diubah tanpa alasan, jangan ditambah tanpa mendaftar di
   sini):
   - `.signin-btn` / `.signin-btn:hover` (`#ffffff`, `#1f1f1f`, `#747775`,
     `#f2f2f2`) — warna brand tombol Google Sign-In, bukan bagian tema;
   - `.preset-amber` `--pa`/`--pi` — swatch pratinjau aksen (literal = nilai
     preset itu sendiri);
   - `.chip-check { color: #241404 }` — ink di atas chip amber; setara
     `--accent-ink` (lihat D11);
   - fallback `var(--danger, #e06c6c)` di `.snip-del:hover`, `.snip-form-err` —
     hanya terpakai kalau variabel hilang (lihat D11);
   - `rgba(0,0,0,.55)` scrim `.settings-scrim`, `rgba(0,0,0,.42)`
     `--shadow-drawer`, dan `color-mix()`/gradien skeleton yang sudah memakai
     `var()`.

   Audit: `awk 'NR>140 && /#[0-9a-fA-F]{6}/' src/styles.css` harus menghasilkan
   **tepat 7 baris** (378, 382, 1074, 1098, 1470, 1475, 1476). Angka berubah =
   ada hex baru, periksa.
2. **Kontras**: `#6a6a6a` tidak boleh jadi warna teks informatif, label, hitungan,
   timestamp, atau placeholder (3.59:1 di page). Placeholder memakai `--dim`.
3. **Hairline tidak boleh jadi batas kontrol** (`--border` 1.28:1, `--hairline`
   1.35:1). Batas kontrol = step surface atau aksen.
4. **Aksen hanya untuk state**: biru = seleksi/pane fokus/port, hijau = live,
   amber = warning/badge/aksi primer, merah = gagal/destruktif. Sisanya abu.
5. **Radius** hanya dari skala 6/8/10/999. Tidak ada radius baru.
6. **Nol gradient/glow/shadow** kecuali `--shadow-drawer` pada drawer, modal
   Settings, dan popover akun (aturan Dusk yang sudah ada, INV-21).
7. **Nol webfont**: stack sistem/lokal saja (NFR-3). Inter/Geist di `--font-ui`
   adalah preferensi lokal, bukan unduhan.

### 2.4 Preset

- v3 **hanya** mendefinisikan ulang nilai Dusk (`:root`). Slate/Ink/Light tetap
  blok override dengan nama variabel yang sama; `color-scheme: light` di Light
  tidak berubah.
- Tidak ada preset yang boleh mewarisi hex Dusk. Kalau sebuah komponen baru butuh
  warna di luar token, tambahkan tokennya ke **keempat** blok — bukan hex lokal.
- `--accent` tetap aksen personal hasil picker (default `#e2a35c`).
  **Jangan** remap ke biru v3: `read_settings` tidak bisa membedakan "default
  fresh" dari "default yang sengaja disimpan", jadi remap otomatis = menimpa
  pilihan pengguna secara diam-diam. Biru v3 hidup di `--selection`.
- `--accent-ink` tetap dihitung `guardedAccentInk()` (kontras teks di atas aksen).

### 2.5 `src/theme-palettes.json`

Palet xterm/CodeMirror adalah SSOT terpisah (`docs/specs/theme-palettes/tsd.md`).
Wave ini **hanya** merepaint entri `dusk` agar cocok dengan permukaan baru:

- terminal `background` = `--term` (`#0a0a0a`), `foreground` = `--text`,
  `cursor` = `--accent`;
- editor `background` = `--bg` (`#0d0d0d`);
- ANSI diturunkan dari palet chrome (green = `--live` sage, red = `--danger`,
  yellow = `--accent`).

Gate: `node qa-reports/theme-contrast.mjs` harus PASS untuk keempat preset
sebelum dan sesudah edit. Slate/Ink/Light **tidak disentuh**.

### 2.6 Verifikasi diff kecil (dijalankan per unit)

```
git diff --stat HEAD -- src/styles.css src/theme-palettes.json
grep -nE "#[0-9a-fA-F]{6}" src/styles.css | awk -F: '$1>140'      # harus kosong
grep -nE "@import|url\(" src/styles.css                            # harus kosong
node qa-reports/theme-contrast.mjs
```

---

## 3. Keputusan (d) — jendela, breakpoint, geometri

### 3.1 Ukuran mengikat (dari `src-tauri/tauri.conf.json`, tidak diubah)

| Properti | Nilai |
|---|---|
| `width` × `height` | **1100 × 720** |
| `minWidth` × `minHeight` | **760 × 480** |

Mock desain digambar di kanvas **1440 × 900** (PNG 2880 × 1800 = 2×). Itu
**bukan** ukuran wajib dan bukan target build: 1440 × 900 hanya breakpoint uji
layout terlebar. Tidak ada `width`/`height` baru di config, tidak ada
`minWidth` dinaikkan, tidak ada `resizable:false`.

### 3.2 Breakpoint yang berlaku (sudah ada di `styles.css`)

| Breakpoint | Efek | Status |
|---|---|---|
| `max-width: 1000px` | `.fleet-setup` jadi 1 kolom, `.fleet-panel` padding 16px | dipakai, diuji |
| `max-width: 700px` | `.settings-scrim` padding 12px, `.settings-body` kolom, `.settings-nav` horizontal, `.preset-grid` 2 kolom | diuji di 760? lihat §3.3 |
| `max-width: 520px` | sembunyikan `#sb-enc/#sb-eol/#sb-shell/#sb-xfer/#sb-ver`, panel auto-collapse | **dead code di jendela produk** (minWidth 760); jangan dijadikan sandaran |
| `max-height: 600px` | Fleet monitor-mode dipadatkan (padding, tabel 86px) | dipakai, diuji 760×480 |
| `prefers-reduced-motion` | matikan animasi/transisi | wajib tetap ada |

Aturan: **tidak ada** breakpoint baru di bawah 760px. Kalau sebuah layout rusak di
760×480, perbaiki layoutnya (min-width/overflow), jangan menambah media query di
bawah minimum produk.

### 3.3 Geometri shell (terikat)

| Elemen | Nilai | Sumber |
|---|---|---|
| `#nav-rail` | 48px (expanded **dan** collapsed) | `styles.css` |
| `#section-panel` | 202px default, `max-width: 504px` | `styles.css` |
| Total sidebar expanded | **250px** (48 + 202, divider tidak menambah) | diukur di evidence |
| `#panel-toggle` | 28×28, `left:10 top:6` (garis tabbar) | `styles.css` |
| `#tabbar` | 40px | `styles.css` |
| `#status-bar` | 24px (`--bar-h`) | `styles.css` |
| Baris host | 34px (desain 36px; deviasi §9-D1) | `styles.css` |
| Rail item | 36×36 | `styles.css` |
| Settings modal | 900×620, `max-width:94vw`, `max-height:92vh` | `styles.css` |
| Divider split terminal | 4px | `styles.css` |

### 3.4 Aturan layout yang mengikat

1. **Nol horizontal scroll di level dokumen** pada 1440×900, 1100×720, dan
   760×480. Yang boleh scroll hanya region yang punya `overflow:auto` sendiri
   (`#host-list`, `.sftp-list`, `.fleet-panel`, `.settings-content`, `#tabs`).
2. Panel width: `saved = localStorage["sb-width"]` (default 202); total diklem
   `[250, min(552, innerWidth − 360)]`. `sb-width` tetap berarti lebar **panel**
   (bukan total): 248 tersimpan → total 296.
3. Parse `sb-width` dengan `Number.isFinite(Number(s))`; blank/non-numerik/NaN
   → default. Jangan `parseInt` parsial.
4. Jangan menulis storage saat startup, collapse, atau resize jendela. Persist
   hanya setelah drag pengguna selesai (`mouseup`).
5. `hosterm.panel-collapsed === "1"` → collapsed; selain itu expanded. Collapsed
   = panel disembunyikan, rail 48px **tetap terlihat**.
6. Setiap elemen baru di `#main` memakan tinggi panel: rantai tinggi
   `#main` (kolom) → `#panels` (absolut) → `.sftp-wrap` 100% → `.sftp-panes`
   flex → list `flex:1; overflow:auto`. Wajib dicek di smoke
   (`panel.clientHeight === #panels.clientHeight`).
7. Di 760×480 isi Settings lebih tinggi dari area pandang: footer Done harus tetap
   terlihat dan field bawah **harus** dapat dicapai lewat scroll/fokus. Screenshot
   saja bukan bukti; uji dengan keyboard.

---

## 4. Keputusan (c) — pemetaan 7 screen ke komponen/state existing

Aturan umum sebelum tabel: **tidak ada angka, path, host, transcript, progress,
atau status palsu**. Semua nilai berasal dari state/IPC yang sudah ada. Mock
literal (`prod-web-01`, `staging-db`, `cache-eu-01`, `edge-sfo-02`,
`mekl@10.0.0.12`, `/var/www/app`, `09:41`, `4 hosts`, `24 snippets`, `1 run`)
tidak boleh muncul di `src/` maupun `index.html`; itu check wajib di gate (§8.1).

### 4.1 Screen 01 — shell expanded

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Titlebar 44px: hamburger + search pill + icon cluster | **Tidak dibuat.** Hamburger = `#panel-toggle` (28×28, di garis tabbar). Search = `#host-search` di panel + `Ctrl/Cmd+K`. Icon cluster = rail `Tools` (`#rail-tools` → `#shell-tools`) | `setPanelCollapsed`, `selectSection`, `openFleet`, `openSftp` | Jangan menambah titlebar kedua atau search kedua (duplikat kontrol + memakan 44px tinggi) |
| Sidebar 250px: Hosts/Keys/Ansible + host rows + tools + footer | `#nav-rail` (`.rail-item[data-view]`), `#section-panel`, `#view-host/#view-keys/#view-ansible`, `#host-list`, `.panel-host-controls` (`#btn-raw/#btn-local/#btn-reload`) | `hosts` dari `read_ssh_config`, `renderHostList`, `hostHasLiveSession` | Jangan menulis angka host/snippet/run fiktif. Panel tidak menampilkan count (§9-D4) |
| Host row: dot + nama + metadata kanan | `.host-item` + `.h-dot(.live)` + `.h-name` + `.h-key` + `.h-acts` | dot = `ptyId != null`; metadata = tooltip `user@host:port` | Jangan menampilkan `1 tab · split`/`idle`/`failed` (state itu tidak ada per host) |
| Tab strip + mode switch Terminal/Snippets/AI | `#tabbar`, `#tabs`, `#mode-terminal/#mode-snippets/#mode-ai` | `makeTab`, `activateTab`, `setSnippetDrawer`, `setAiDrawer` | Jangan pindahkan mode switch keluar tabbar |
| Work area split 2 pane + focus line | `.term-split` / `.term-side` / `.term-divider`, `.term-side.focused` | `splitTerminal`, `fitActiveSessions`, `pty_resize` | Fokus pane tetap `--accent` underline; label pane dari session (§4.4) |
| Status bar (lihat §4.8) | `#status-bar` | `updateStatusBar()` | Jangan menambah segmen yang tidak punya field |

### 4.2 Screen 02 — shell collapsed

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Rail 48px, label hilang, ikon workspace tetap | `body.panel-collapsed` → `#section-panel,#sb-resize{display:none}`; `#nav-rail` 48px | `setPanelCollapsed(true)`, `syncRailExpanded` | Jangan menyembunyikan rail (regresi v0.17.0 yang pernah terjadi) |
| Ikon workspace + tools di rail | `.rail-item[data-view]` ×3 + `#rail-tools` + `#user-chip` | `onRailClick`, popover `#shell-tools` dengan `positionShellPopover` | Jangan memindahkan Settings ke rail (14px gear ambigu; Settings app-level) |
| Tooltip rail | `title` + `aria-label` pada tiap `.rail-item` | — | Jangan mengandalkan tooltip untuk satu-satunya label kontrol berteks |
| Status bar `⇅ idle` | `#sb-xfer` | `updateStatusBar` (cek `.xfer-bar.on`) | Jangan menampilkan throughput/progress (tidak ada field) |

### 4.3 Screen 03 — SFTP dua pane

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Dua pane lokal/remote | `#sftp-panel-template` → `.sftp-wrap`, `.sftp-panes`, `.sftp-pane`, `.pane-head`, `.loc-list`, `.sftp-list` | `openSftp(host)`, `renderSftp`, `renderLocalPane` | Template statis + `textContent`; jangan `innerHTML` data host |
| Judul pane remote | `.sftp-remote-title` = `${host} — remote` | `sftpSessions.get(tabId).host` | Jangan menambah cwd/status koneksi fiktif |
| Kolom NAMA/UKURAN/DIUBAH/IZIN | `.sftp-columns` + `.sftp-row` (name/size) | `sftp_list` / `local_list` | Kolom DIUBAH/IZIN tidak dirender: DTO tidak menyediakannya — jangan mengarang `—` sebagai data |
| Toolbar Up/Go/Refresh + path | `.sftp-toolbar` (`*.loc-*`, `.sftp-path`, `.sftp-go`, `.sftp-refresh`) | `sftpSessions.path`, `invoke("sftp_list")` | Path kosong = home; jangan menulis path contoh |
| Download/Upload + transfer strip | `.ph-acts` (`.sftp-download`, `.sftp-upload`), `.xfer-strip`, `.xf-row` | `transfer()`, `sftp_upload`/`sftp_download`, event progress existing | Jangan menambah probe throughput atau "remote status" |
| Penanda sumber/target transfer | `.pane-head .chip` + kelas `src`/`dst` | `chipEls` di `openSftp` (dari seleksi pane `__sel`) | Chip adalah penanda peran pane, **bukan** jumlah item |
| `4 items` (count per pane) | **tidak dirender** | `entries.length` tersedia dari `sftp_list`/`local_list` | Deferred; kalau ditambah nanti, ambil dari `entries.length`, jangan angka tetap |

### 4.4 Screen 04 — Settings / AI

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Modal Settings + nav seksi | `#settings-scrim`, `#settings-panel`, `.settings-nav`, `#settings-appearance/#settings-ai/#settings-approvals/#settings-general` | `openSettings`, `selectSettingsSection`, `closeSettings("save"\|"discard")` | Jangan menambah modal kedua; jangan menghapus `#settings-done` |
| Endpoint / Model / Protocol / API key | `#ai-endpoint`, `#ai-model`, `#ai-protocol`, `#ai-key`, `#ai-key-state`, `#ai-remote` | `read_ai_settings`, `write_ai_settings`, `ai_chat`, keyring | Jangan menampilkan key tersimpan; status hanya `Saved`/`Not saved`/`keyring unavailable` |
| Send test / Save | `#ai-test` (aktif hanya untuk **saved store**), `#ai-save`, `#ai-status`, `#ai-backend-label` | `testAiBackend`, `persistAiSettings` | Jangan menguji draft; jangan auto-save |
| Exit: X/scrim/Escape = discard, Done = save | `#settings-close`, `onOverlayEscape`, `#settings-done` | `persistSettings("discard"\|"save")` | Draft AI tidak boleh tertulis saat discard |
| Approvals list | `#approvals-list`, `#approvals-empty`, `#approvals-status`, `APPROVAL_ITEM_TEMPLATE` | `read_settings` allowlist, `revokeApproval` | Exact host + exact command; jangan mengubah pola/pattern |
| Appearance (preset + accent) | `.preset-grid`, `#accent-input`, `#accent-hex`, `#accent-reset` | `applyTheme`, `applyAccent`, `guardedAccentInk` | Jangan remap aksen tersimpan |

### 4.5 Screen 05 — approval + connect

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Kartu proposal: host, command bytes, Run once / Always allow / Reject | `AI_TURN_TEMPLATE` (`.approval-*`), tombol `Run once`, `Always allow`, `Reject` | `runAiOnce`, `alwaysAllowAi`, `rejectAi`, `executeAiCommand` | Inline card **dipertahankan** (bukan modal kedua). Command ditampilkan persis byte-nya |
| Revoke dari Settings | `.approval-item` + `.approval-revoke` | `revokeApproval(index)` | Jangan menghapus revoke |
| Dialog Connect + Password | `#pass-dialog` (passphrase prompt), `#modal` host editor, flow password sidecar | `passphrasePrompt`, `startPty` | Jangan menambah dialog password kedua; jangan menampilkan password tersimpan |
| Status bar | §4.8 | — | — |

### 4.6 Screen 06 — Fleet Run

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Panel + tab | `#fleet-panel-template`, `#fleet-tab-template`, `#fleet-target-template`, `#fleet-result-template` | `openFleet`, `fleetClone`, `activateTab` | Nol eksekusi saat navigasi; template statis |
| Targets + eligibility | `.fleet-picker`, `.fleet-target`, `.fleet-eligibility` | `hosts` (`read_ssh_config`), `fleetKnownSkip` | Eligibility hanya dari DTO + aturan skip yang diketahui; backend tetap otoritatif |
| Command/script + timeout/concurrency | `.fleet-mode`, `.fleet-text`, `.fleet-file`, `.fleet-timeout` (5..600), `.fleet-concurrency` (1..20) | `fleet_start`, batas 2.097.152 byte UTF-8, `TextDecoder(fatal)` | Jangan menurunkan/menaikkan batas; jangan kirim file biner |
| Konfirmasi | `dialog("Confirm Fleet Run", …)` dengan bytes persis | `fleetStart` | Jangan menambah auto-run |
| Hasil per host | `.fleet-results` table, `.fleet-host-status`, `.fleet-exit`, `.fleet-preview`, `.fleet-detail`/`.fleet-output` | event `fleet://output\|host\|summary/{run_id}`, `fleetDone`, `fleetFinish` | Jangan mengarang progress/durasi per host; `elapsed_ms` hanya di summary run |
| Retensi output | `fleetKeep` (`FLEET_RETAIN` 65.536 byte, 512 chunk) | — | Jangan menyimpan transcript penuh kedua di DOM/state |
| Monitor-first setelah Run | `.fleet-run-context` + `.fleet-setup-toggle` (`aria-expanded`) + `fleetSetup` | — | Membuka setup tidak boleh menjalankan command atau mengubah snapshot run |
| Stop | `.fleet-stop` | `fleet_stop` (`runId` camelCase) | Stop = stop SSH lokal; remote bisa lanjut; jangan klaim replay/resume |
| Rerun failed / Copy output | **Tidak dirender** | — | Jangan menambahkan aksi tanpa dukungan backend |

### 4.7 Screen 07 — empty first run

| Blok desain | Anchor existing | Data/behavior | Larangan |
|---|---|---|---|
| Empty state: judul + paragraf + 3 aksi | `#workspace-empty` (`#workspace-empty-title`, `#empty-add`, `#empty-raw`, `#empty-local`) | `syncWorkspaceEmpty()` (tampil bila `hostsLoaded && hosts.length===0 && openTabIds().length===0`) | Jangan membuat koneksi/network saat render |
| Host list note | `.list-state` di `#host-list` | `renderHostList()` saat `hosts.length===0` | Jangan mengarang "config not found" bila error sebenarnya lain |
| Status bar kosong jujur | `#sb-left` kosong, `#sb-live` = `0 live` | `updateStatusBar()` | Jangan menambah segmen `0 hosts` |
| Tabel deteksi (`~/.ssh/config not found`, `keys 0 files`, `Drive: sign in`) | **Deferred** | butuh probe baru (`list_identity_files`, `google_account`) | Jangan mengarang baris tabel; menambah probe = IPC baru = di luar non-goal |
| Sidebar angka nol (Hosts 0, Keys 0, Snippets —) | **Deferred** | panel tidak punya slot count | Jangan menambah count tanpa sumber data |

### 4.8 Status bar — field yang mengikat

| Segmen | Sumber | Aturan |
|---|---|---|
| `#sb-left` | `sessions`/`splitSessions`/`sftpSessions`/`editorSessions` → `hostName`, lalu `hosts` | Format `host · user@host:port · connected\|idle`; kosong bila tab tanpa host. **Tanpa cwd** |
| `#sb-live` | `[...sessions.values(), ...splitSessions.values()].filter(s => s.ptyId != null).length` → `${n} live` | Jangan pakai kata `live` untuk host; sesi lokal ikut dihitung |
| `#sb-enc` `#sb-eol` `#sb-shell` | statis `UTF-8` / `LF` / `shell` | `shell` bukan login shell pengguna |
| `#sb-clock` | `new Date()` tiap update | — |
| `#sb-xfer` | `.xfer-bar.on` | `⇅ transfer` atau `⇅ idle`, **tidak pernah** count |
| `#sb-ver` | `APP_VERSION` (`main.ts`) — sinkron `package.json` + `tauri.conf.json` | Wajib disinkronkan saat bump |
| `2 of 4 hosts running` | **tidak dirender** | Duplikat pill sidebar; brief sendiri menandainya mock-only (§9-D2) |

---

## 5. Aturan anti-data-palsu (lintas screen)

1. Semua teks dinamis masuk lewat `textContent` pada template statis
   (`staticElement`/`staticTemplate`), **bukan** `innerHTML` (ADR-8). Pengecualian
   yang sudah ada: `ICONS`/`kindIcon` statis.
2. Count/angka hanya dari: `hosts.length`, `sessions.size + splitSessions.size`,
   jumlah entri listing, `fleet` summary dari backend, `read_user_snippets`.
3. Status koneksi hanya `hostHasLiveSession()` (PTY hidup). Jangan menyimpulkan
   gagal dari stderr.
4. Progress/throughput/durasi per host tidak dirender karena tidak ada field.
5. Placeholder di `input`/`textarea` adalah contoh format, bukan data host nyata.
6. Empty state harus menyebut kondisi sebenarnya (`no hosts`, `config error`
   dengan pesan error asli), tidak boleh menyamarkan error sebagai "belum ada".
7. Semua string host/path yang dirender wajib berasal dari DTO; alias hostile
   (`-`, wildcard, newline) ditangani seperti `fleetKnownSkip`/`renderHostList`.

---

## 6. Keputusan (e) — fitur di luar 7 screenshot tetap terbuka

Semua entri di bawah **wajib** tetap dapat dicapai setelah reskin v3. Kolom
"Rute" adalah jalur klik/keyboard yang harus tetap hidup; kolom "Jangan rusak"
adalah invariant yang sudah diuji smoke.

| Fitur | Rute/navigasi | Anchor | Jangan rusak |
|---|---|---|---|
| Keys manager | Rail → ikon Keys (`#nav-rail .rail-item[data-view="keys"]`) → panel `#view-keys` (`#sb-keys-add`, `#sb-keys-list`, `#sb-keys-err`); modal `#keys-modal` dari editor host | `selectSection("keys")`, `renderKeysList`, `create_identity_file`, `delete_identity_file`, `write_identity_file`, `rename_identity_file` | Nama file basename + tooltip path; edit hanya managed key; `refreshKeyViews` sinkron dua surface |
| Ansible runner | Rail → Ansible (`[data-view="ansible"]`) → panel `#view-ansible` (`#sb-ansible-open`) → tab runner | `openAnsible`, `check_ansible`, `pick_playbook`, `ansible_run`, `ansible_history` | Dry-run wajib sebelum run; history terpisah per host |
| Snippets | Tools popover → Snippets (`#tool-snippets`) **atau** mode switch `#mode-snippets` → drawer `#snippet-drawer` | `openSnippetDrawer`, `renderSnippets`, `read_user_snippets`, `write_user_snippets` | Bundled set kosong → `—`, bukan `0`; form tersembunyi sampai `+ New` |
| AI Assistant | Tools popover → Assistant (`#tool-ai`) **atau** `#mode-ai` → drawer `#ai-drawer` | `setAiDrawer`, `sendAiMessage`, `ai_chat`, `#ai-setup` | Proposal-only; eksekusi hanya lewat Run once/Always allow |
| Settings (semua seksi) | Tools popover → Settings (`#tool-settings`) **atau** menu akun `#acct-settings-btn` → `#settings-scrim` | `openSettings`, `selectSettingsSection` | Escape/X/scrim = discard; Done = save fail-closed |
| Fleet Run | Tools popover → Fleet Run (`#tool-fleet`) → tab `kind-fleet` | `openFleet` | Satu run aktif; nol eksekusi saat navigasi |
| Account + Drive backup/restore | Rail footer `#user-chip` → `#signin-popover` (`#signin-btn`, `#drive-backup-btn`, `#drive-restore-btn`, `#signout-btn`, `#drive-status`) | `initGoogleAccount`, `google_sign_in`, `drive_backup`, `drive_restore`, `drive_list_backups`, `passphrasePrompt` | Popover non-modal, focus cycle + Escape, toast auto-close 5s; tidak ada token di log |
| Raw config | Panel footer `#btn-raw` **dan** empty state `#empty-raw` | `openRaw`, `read_config_raw`, `write_config_raw`, `rawDirty` | Comment/order/unknown line dipertahankan; dirty guard |
| Host editor / Add host | Panel header `#btn-add` **dan** empty state `#empty-add` | `openEditor`, `save_host`, `delete_host` | `dirtyDialog` sebelum tutup; password sidecar 0600 |
| Remote editor | SFTP row → editor tab (`.ed-*`) | `openRemoteEditor`, `sftp_read_file`, `sftp_write_file` | Ctrl+S di panel; reload saat dirty pakai `dialog()`; `.ed-status` satu kanal pesan |
| SSH/SFTP install guide | Startup check → `#ssh-modal` (blocking, `openOverlay`) | `startupBinaryCheck`, `openSshGuide`, `renderGuideState`, `recheckBinaries`, `binaryBlocked` | Blokir aksi bila binary hilang, tanpa menutup shell; jangan stack modal |
| Split terminal / tab menu | Drag tab ke `#tab-split-zone`; `#tab-menu` | `splitTerminal`, `showTabMenu`, `closeTab` | Listener window lewat `AbortController` per split; `markTabDead` tanpa string dinamis |

**Aturan navigasi v3**: rail hanya berisi 3 workspace (Hosts/Keys/Ansible) +
`Tools` + akun. Settings **tidak** kembali ke rail. Setiap fitur di atas harus
punya minimal satu rute yang tidak bergantung pada hover (keyboard-reachable) dan
tidak boleh hilang saat panel collapsed (rail tetap terlihat; drawer/tab tetap
bisa dibuka dari tabbar).

---

## 7. Keputusan (b) — urutan unit & kepemilikan file

### 7.1 Prinsip anti-konflik

1. **Satu penulis per file pada satu waktu.** `src/main.ts`, `src/styles.css`,
   `index.html`, `src/theme-palettes.json`, dan `qa-reports/headless-smoke.mjs`
   tidak boleh punya dua penulis bersamaan. Unit dijalankan serial.
2. **Disiplin append**: blok CSS baru ditambahkan di akhir `styles.css` dengan
   komentar penanda unit (`/* ===== v3: <screen> ===== */`), bukan disisipkan di
   tengah aturan lama. Konflik merge jadi appends di ujung file.
3. **Template HTML baru** diletakkan di blok `<!-- Static templates cloned by the
   renderer -->`, setelah template terakhir; jangan menyelipkan di antara modal.
4. **Fungsi TS baru** diletakkan sebagai section ber-komentar
   (`// ---------- <nama> ----------`) dan tidak menyentuh fungsi lain kecuali
   titik sambung yang disebut unit.
5. **Palette** hanya disentuh unit shell; unit lain dilarang mengubah
   `src/theme-palettes.json`.
6. **`src-tauri/**`, `package.json`, `package-lock.json`, `tauri.conf.json`**:
   read-only untuk seluruh wave.

### 7.2 Urutan unit (final)

| Unit | Isi | Allowed files | Status |
|---|---|---|---|
| **U0** baseline | snapshot 164 record + hash, log cargo/build/smoke pra-edit | `qa-reports/evidence/t_45def4ea/baseline-*` | selesai |
| **U-V3-1** shell + token + navigasi | `:root` Dusk v3, 3 preset tetap, `theme-palettes.json` dusk repaint, rail 48/panel 202, tools popover, `#workspace-empty`, status bar tetap, footer grid | `styles.css`, `theme-palettes.json`, `main.ts`, `index.html` | selesai (`t_dedd6ecc`) |
| **U-V3-2** workspace surfaces | SFTP dua pane (template statis), Settings/AI, approval card, `#workspace-empty` wiring, drawer konsisten | `styles.css`, `main.ts`, `index.html` | selesai (`t_e9d0aec9`) |
| **U-V3-3** Fleet | panel+tab+target/result template, adapter `fleet_start`/`fleet_stop`/3 event, retensi 64KiB | `styles.css`, `main.ts`, `index.html` | selesai (`t_145a523f`) |
| **U-V3-4** fidelity repair | label pane split, monitor-first Fleet + disclosure, QA-F3 malformed response | `styles.css`, `main.ts`, `index.html`, `headless-smoke.mjs` | selesai (`t_6d160265`) |
| **U-V3-5** raw-clip fix | `.panel-host-controls` grid 2 baris + `v3SidebarClips()` regression | `styles.css`, `headless-smoke.mjs` | selesai (fix-raw-clip) |
| **U-V3-6** polish (sisa) | (a) tambah `--hover` `#1f1f1f` ke 4 blok token + pakai pada hover di atas permukaan `--raised`; (b) normalisasi `.fleet-heading h1` 22px → 20px (atau daftarkan deviasi); (c) baris index `docs/README.md` (dijadwalkan bersama pemilik docs dirty, bukan unit ini) | `styles.css` (+ `docs/README.md` hanya bila pemiliknya sudah commit) | **belum** |
| **U-V3-7** commit & handoff | commit path eksplisit (source + smoke + docs/tsd + evidence), hash manifest, request review | git index (path eksplisit) | **belum** |

Unit berikutnya **tidak boleh** mulai sebelum unit di atasnya menyatakan selesai
dan menyerahkan hash file. Kalau dua unit menyentuh file yang sama, urutannya
mengikat (bukan opsional).

### 7.3 Detail U-V3-6 (satu-satunya pekerjaan source yang tersisa)

1. `--hover: #1f1f1f` di `:root` (Dusk) + nilai turunan untuk `slate`, `ink`,
   `light` (satu langkah di atas `--raised` masing-masing preset, mis.
   slate `#33404c`, ink `#2f2f2f`, light `#e8e1d2`).
2. Ganti `background: var(--raised)` pada aturan `:hover` yang **permukaan
   induknya** sudah `--raised`/`--surface` dengan `var(--hover)`. Audit:
   `grep -n ":hover" src/styles.css | grep "var(--raised)"` → 14 baris.
   Terkonfirmasi tidak terlihat (hover = warna yang sama dengan latar):
   - `button:hover` (baris 139) di dalam `#shell-tools` (bg `--raised`);
   - `#tab-menu button:hover, #host-menu button:hover` (bg `--raised`);
   - `.h-acts button:hover` di dalam `.host-item:hover` (bg `--surface`);
   - `.drive-btn:hover` di dalam `.signin-popover` (bg `--raised`).
   Sisanya (`.btn-secondary`, `.drawer-close`, `.copy-btn`, `.snip-edit`,
   `.snip-del`, `.xf-retry`, `.ans-host-row`, `.restore-row`, `.tab .x`,
   `.sftp-row .dl`) ber-induk `--bg`/`--sidebar` dan **sudah** terlihat —
   biarkan, jangan diubah.
3. Jangan mengubah hover baris yang resting-nya `--bg`/`--sidebar` (sudah terlihat).
4. Gate: `theme-contrast.mjs` PASS 4 preset, build 0, smoke ≥ 725 tanpa FAIL/ABORT,
   screenshot ulang 3 viewport untuk screen 01/02.
5. (d) opsional, hanya kalau (a)-(b) sudah PASS: ganti `.chip-check` `#241404`
   dengan `var(--accent-ink)` dan samakan fallback `var(--danger, …)` ke
   `var(--danger)` polos. Kalau dikerjakan, jalankan ulang gate penuh.

Baris index yang harus ditambahkan ke `docs/README.md` (milik pemilik docs dirty,
satu baris, tempel apa adanya):

```markdown
| [tsd/redesign-v3/tsd.md](tsd/redesign-v3/tsd.md) | Design v3 implementation: token mapping, 7 screens to existing anchors, unit order, gates, deviations | Implemented (uncommitted) |
```

Catatan: `docs/README.md` saat ini **belum punya satu baris pun** untuk
`docs/tsd/**` (direktori itu belum masuk index sama sekali, termasuk
`theme-palettes-v1.md` dan `ansible-v1.md`). Jadi ini pekerjaan index yang lebih
besar, bukan satu baris; jangan diselesaikan dengan menempel satu baris saja lalu
mengklaim index beres.

---

## 8. Gate, bukti, dan preservasi

### 8.1 Gate wajib (floors, tidak boleh turun)

| Gate | Floor | Catatan |
|---|---|---|
| `npm run build` | exit 0, 0 TS error | `tsc && vite build` |
| `cargo test --manifest-path src-tauri/Cargo.toml --lib` | **262 passed / 0 failed** | backend tidak diubah, angka harus tetap |
| `node qa-reports/headless-smoke.mjs` | **≥ 725 check, 0 FAIL, 0 ABORT, CSP 0** | floor monoton; check lama tidak boleh dihapus/dilonggarkan |
| `node qa-reports/theme-contrast.mjs` | PASS 4 preset | wajib setelah sentuh token/palette |
| Screenshot matrix | 7 screen × 3 viewport (1440×900, 1100×720, 760×480) × expanded/collapsed | PNG opaque (alpha 255), dari `dist` aplikasi, fixture netral |
| Mock-literal sweep | 0 hit | `grep -rE "prod-web-01\|staging-db\|cache-eu-01\|edge-sfo-02\|10\.0\.0\.12" src index.html` |
| No-overflow | 0 horizontal scroll dokumen di 3 viewport | diukur via browser probe |

Menambah check baru: tambahkan di akhir suite, pertahankan semua check lama
verbatim. Setiap check lama yang berubah wajib punya alasan tertulis + cakupan
setara di laporan unit.

### 8.2 Commit (U-V3-7)

Working tree membawa pekerjaan docs/qa yang bukan milik wave ini dan **sudah
staged** (41 rename). Karena itu commit wajib memakai path eksplisit:

```
git add docs/tsd/redesign-v3/tsd.md docs/tsd/redesign-v3/implementation.md
git commit -- docs/tsd/redesign-v3/ \
  src/main.ts src/styles.css index.html src/theme-palettes.json \
  qa-reports/headless-smoke.mjs
```

`git commit -- <path>` hanya mengambil path itu dan **tidak** menyeret rename
staged lain. Dilarang: `git add -A`, `git commit -a`, `git reset`, `git stash`,
`git checkout -- .`, `git restore .`.

### 8.3 Preservasi

- 164 record baseline: 161 file terlindungi harus tetap identik (3 sisanya =
  file yang memang diubah wave ini).
- 5 docs dirty + `docs/README.md` + `docs/UX/**` + `docs/specs/**`: nol byte
  berubah. `docs/tsd/redesign-v3/tsd.md` (dokumen ini) satu-satunya file docs
  baru.
- `src-tauri/**`, `package.json`, `package-lock.json`, `tauri.conf.json`,
  `scripts/**`: nol byte berubah.
- Evidence unit lama **immutable**: rerun memakai folder baru
  (`HOSTERM_V3_EVIDENCE_DIR=<unit>/<run>`), jangan menimpa screenshot/geometry
  handoff sebelumnya.
- `.git/index` mtime & isi diff dicatat sebelum/sesudah tiap unit.

### 8.4 Verifikasi preservasi (dijalankan 2026-12-01, sebelum commit TSD)

```
awk -F'"' '/"path":/{p=$4} /"sha256":/{print $4"  "p}' \
  ~/.hermes/cache/scratch/hosterm-v3-implementation-baseline-20261130T233715Z/baseline.json \
| while read -r h f; do
    cur=$(sha256sum -- "$f" 2>/dev/null | cut -d' ' -f1)
    [ "$h" = "$cur" ] || echo "CHANGED $f"
  done
```

Hasil: **164 record dibandingkan, 3 CHANGED, 0 MISSING** — `index.html`,
`src/main.ts`, `src/styles.css`, yaitu tepat file milik unit v3. 161 file lain
(termasuk 5 docs dirty, `docs/README.md`, `docs/UX/**`, `docs/specs/**`,
`src-tauri/**`, `scripts/**`) byte-identik dengan baseline. Tidak ada penimpaan
docs dirty.

### 8.5 Evidence yang sudah ada

`qa-reports/evidence/t_45def4ea/`: `baseline-{cargo,build,smoke}.log`,
`baseline-audit.json`, `uiux-preflight.md`, `fleet-contract-security.md`,
`manager-*-audit.json`, `uiux-final/report.md`, `uiux-recheck/report.md`,
`qa-final/final-summary.json`, `qa-post-repair/`, `security-final/`,
`nano-review/report.md`, `fix-raw-clip/`.

Angka final yang tercatat: cargo 262/262, build exit 0, canonical smoke 721/721
(pre-fix-raw-clip) → **725/725** setelah 4 check `v3SidebarClips()`, CSP 0,
browser matrix 123/123 (×2), two-host race 15/15, focused 73/73.

---

## 9. Deviasi terdaftar & batas

| # | Deviasi | Alasan | Tindakan |
|---|---|---|---|
| D1 | Baris host 34px (desain 36px) | Nilai Dusk shipped; menaikkan ke 36px menambah tinggi daftar dan mengubah smoke geometry | Diterima; dokumen ini mencatat 34px sebagai nilai produk |
| D2 | Segmen status bar `N of M hosts running` tidak dirender | Duplikat pill sidebar; brief menandainya mock-only; tidak ada field shipped | Ditolak permanen kecuali ada keputusan produk baru |
| D3 | `--bg-hover` belum ada | Hover di atas `--raised` jadi tak terlihat | U-V3-6 (belum) |
| D4 | Panel tanpa count (Hosts 4, Snippets 24, Fleet 1 run) | Count butuh state/IO tambahan per baris panel; Tools popover hanya aksi | Deferred; boleh ditambah hanya dengan sumber data nyata |
| D5 | Empty state tanpa tabel deteksi & tanpa angka nol di sidebar | Butuh probe IPC baru (`list_identity_files`, `google_account`) | Deferred (non-goal backend) |
| D6 | Settings tetap modal shipped; approval tetap inline card | Menghindari dua modal/two-source untuk alur yang sudah diuji | Diterima; dinilai UIUX final |
| D7 | Judul Fleet 22px (desain 20px) | Belum dinormalisasi | U-V3-6 (b) atau daftarkan sebagai deviasi final |
| D8 | Tab title ter-clip keras di 760 tanpa ellipsis aktif | `.tab { min-width: fit-content }`; accessible name + keyboard + horizontal wheel tersedia | Diterima nonblocking (UIUX); jangan klaim tooltip tab ada |
| D9 | Breakpoint ≤520px tidak pernah aktif di jendela produk (min 760) | Warisan Dusk | Dipertahankan sebagai jaring aman, bukan sandaran desain |
| D10 | Dokumen ini di `docs/tsd/redesign-v3/tsd.md`, bukan `docs/specs/redesign-v3/tsd.md` | Instruksi task menyebut `docs/tsd/`; direktori itu sudah berisi `theme-palettes-v1.md`, `ansible-v1.md`, `redesign-v3/implementation.md` | Ikuti task. Kalau pemilik docs memilih konvensi `docs/specs/<topic>/`, pindahkan dengan `git mv` — isi dokumen tidak berubah |
| D11 | Sisa hex literal non-token: `.chip-check { color:#241404 }` (seharusnya `var(--accent-ink)`), fallback `var(--danger, #e06c6c)` yang sudah usang vs `--danger` `#e07856` | Kosmetik, tidak mengubah tampilan selama variabel ada; menyentuh keduanya butuh rerun theme-contrast | U-V3-6 (d) opsional; kalau tidak dikerjakan, tetap terdaftar di §2.3 sebagai pengecualian resmi |

Batas pembuktian: lingkungan Linux/headless tidak membuktikan Windows/WebView2,
jendela native, SSH/SFTP nyata, atau keyring OS. `:has()` dipakai 17× di
`styles.css` (Fleet monitor mode, `.fleet-panel:has(...)`) — WebView2 evergreen
mendukungnya sejak Chromium 105, tetapi WebView2 yang di-pin/di-frozen di mesin
lama harus diverifikasi manual sebelum rilis.

---

## 10. Checklist traceability (design element → status)

| Design element | Screen | Status |
|---|---|---|
| Token surfaces/lines/text/accents/radii/fonts/chrome | semua | selesai (§2.2) |
| Rail 48 + panel 202 = 250, collapsed 48 | 01/02 | selesai |
| Tools popover (Snippets/Assistant/Fleet/Settings) | 01/02 | selesai |
| Hamburger morph + `aria-expanded` | 01/02 | selesai |
| Host rows: dot live, nama, tooltip addr | 01/07 | selesai |
| Split pane + focus underline + label per pane | 01/05 | selesai (repair F1) |
| SFTP dua pane + transfer strip | 03 | selesai |
| Settings AI (endpoint/model/protocol/key/remote/test/save) | 04 | selesai |
| Approvals list + revoke | 04 | selesai |
| Approval card Run once / Always allow / Reject | 05 | selesai |
| Connect/password dialog | 05 | selesai (flow shipped) |
| Fleet setup/targets/confirm/results/output/stop | 06 | selesai (repair F2) |
| Fleet monitor-first + disclosure | 06 | selesai |
| Empty first run + 3 aksi | 07 | selesai |
| Tabel deteksi first run | 07 | deferred (D5) |
| Sidebar counts | 01/07 | deferred (D4) |
| Status bar host-state | 01/07 | ditolak (D2) |
| Hover token di atas raised | semua | U-V3-6 (D3) |
| Judul 20px di Fleet | 06 | U-V3-6 (D7) |
| Index docs | — | menunggu pemilik docs dirty |
