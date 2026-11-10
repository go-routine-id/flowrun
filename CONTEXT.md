# CONTEXT.md — handoff untuk melanjutkan pengembangan flowrun

> Dokumen ini ditulis agar sesi Claude (atau engineer) berikutnya bisa lanjut
> tanpa menggali dari nol. Update dokumen ini setiap kali ada keputusan/fitur besar.
> Terakhir diperbarui: 10 Nov 2026 (flowmaid 0.38.0; 3 Nov: editor kode ⌨ Code; sebelumnya sinkron pasca-migrasi laptop: drag node + `flow.layout.yaml`, editor `.mmd`, 26 test).

## Apa ini & filosofi

**flowrun** = framework flow-runner dinamis: definisikan alur API multi-langkah
sebagai graf, jalankan *next-next* (demo/manual) atau `--auto` (smoke-test/CI,
exit code ≠ 0 saat gagal). Lahir dari kebutuhan menguji alur order WACCA
(customer ↔ owner) end-to-end secara visual.

Tiga pemisahan yang DISENGAJA (jangan dicampur lagi):
1. **Visual** = mermaid murni (`flow.mmd`) — dirender [flowmaid](https://crates.io/crates/flowmaid) (crate Rust zero-dep). File `.mmd` harus tetap valid mermaid standar (bisa dirender GitHub/editor mana pun).
2. **Eksekusi** = sidecar `flow.yaml` (config per node-id: request/auth/capture/assert) + **env file** per-deployment (`dev.yaml`, gitignored — token/base_url TIDAK PERNAH di-commit).
3. **Engine** (`src/engine.rs`) terpisah dari UI — dipakai CLI & GUI lewat lib (`src/lib.rs`).

## Status saat ini (v0.2.0, tag ada di repo)

| Fitur | Status |
|---|---|
| CLI `flowrun run` interaktif (Enter/s/r/vars/q) + `--auto` (stop-on-fail, exit≠0) + `render` | ✅ |
| Templating `{{var}}`, capture dot-path, assert (status class + equality), `skip_if` | ✅ |
| SVG status live (`--svg`) + preview server mini (`--serve`) | ✅ |
| **Desktop egui** (`flowrun-gui`, feature `gui`): picker file + recent + editor koneksi/token/vars di UI, canvas pan/zoom/follow, panah, label wrap+fit, pulse node aktif, badge role, log panel, JSON tree, copy, "⟳ Hit node ini" (re-run per node) | ✅ |
| **Premium UI (18 Jul)**: tema global gelap + aksen emas ⚡ (`apply_theme`), font fallback lintas-OS agar glyph → ◇ ⟳ tak jadi tofu (`apply_fonts`). Picker ditata ulang: latar gradien+grid, kolom terpusat 660px, hero, kartu `card_lg`, tombol utama, recent klik. Field koneksi kolom-label seragam (`LBL_W=150`, kiri-rata) + `vars seed` toggle manual (bukan `collapsing` yg indent) + baris right-to-left agar field & ikon rata | ✅ |
| Layout: 🐍 **Ular/serpentine** (default utk rantai linear — flow panjang muat layar; sejak 18 Jul via `flowmaid::fold::scene_compact`, grid tangan dihapus), ⇉ LR, ⇊ TD | ✅ |
| **Pick & drag node (19 Jul)**: klik node/edge via `Scene::hit_test` (hitbox manual dibuang); drag node di layar run → `scene::route_partial` me-reroute edge terdampak; posisi yg DIGESER auto-save ke sidecar `flow.layout.yaml` (di sebelah `flow.mmd`, DI-COMMIT agar arrangement dibagi) dan diterapkan di atas layout auto saat load | ✅ |
| **Editor topologi `.mmd` (Agu 2026, commit backup `1f0ccbe`)**: tombol "📝 Edit .mmd" di picker → layar `Editor` terpisah dari `Session` (tanpa worker/HTTP). Tambah node (pilih role Customer/Owner → `style fill`), hapus/rename node, mode "Sambung" utk tambah edge, hapus edge, edit label kondisi edge, Save. Delete/rename node ikut menyinkron `steps` di `flow.yaml` (opsional). Mutasi via `src/graph_edit.rs` + `flowmaid::to_mermaid` | 🟡 sebagian — drag-reposisi di layar editor BELUM; hapus node dinonaktifkan bila `.mmd` pakai `subgraph` |
| **Editor kode (Nov 2026)**: layar "⌨ Code" (masuk dari picker, layar run, atau editor visual) → teks mentah `flow.mmd` + `flow.yaml` (tab, nomor baris, highlight, baris ber-error merah) kiri + preview graf live kanan (debounce 350 ms; preview valid terakhir tetap tampil saat .mmd rusak). Panel *Problems*: error parse per baris + validasi silang via `src/code_check.rs` (steps tak dikenal, auth bukan anggota `auth_profiles`, format `request`, kondisi edge, `skip_if`, DAG/start). Klik node → lompat ke `steps.<id>` atau "＋ Create entry" (kerangka). Save menulis teks APA ADANYA (komentar terjaga), ditolak bila parse gagal; ⌘S; Revert; dialog unsaved saat keluar. Tiap masuk layar membaca ulang file dari disk; editor visual yg dirty wajib di-save dulu | ✅ (belum diuji manual oleh owner) |
| **Percabangan (v0.2)**: kondisi = label edge mermaid (`-->\|pay_mode == cod\|`, `\|else\|` = fallback); GUI modal pilih cabang saat ambigu; `--auto` gagal deterministik; node tak dilalui diredupkan | ✅ |
| **Multi-service (18 Jul)**: `request:` boleh URL absolut (mis. `{{payment_base}}/...`) → satu flow menembus >1 service tanpa hardcode host (host service kedua dari var env file). Path relatif tetap `base_url + path`. Kunci untuk uji pembayaran digital (wacca `:7281` + payment-service `:7282`) | ✅ |
| **Log collapsible (18 Jul)**: detail payload/response tiap step default TERTUTUP; klik satu entri = buka satu (`push_id(i)` per baris cegah tabrakan ID egui); tombol "expand all/collapse all" di header log | ✅ |
| **UI 100% English (18 Jul)**: seluruh string GUI + CLI (`--help` clap) + pesan engine/flow/config error ke bahasa Inggris. Komentar kode SENGAJA tetap Indonesia (tak tampil ke user) | ✅ |
| Unit test 36/36 (parser, engine, cabang, mock HTTP via std TcpListener, `graph_edit`, round-trip `save_flow_config`, mismatch editor→runner, `code_check`) — hijau 3 Nov 2026 | ✅ |

**SUDAH diuji e2e ke backend nyata** (17 Jul 2026): 16/16 langkah hijau
melawan wacca-service terbaru + DB dev — order COD customer↔owner sampai
`completed` + timeline. Blocker lama ("owner hanya Google OAuth") KELIRU:
login password tersedia di account-service (`POST /api/v1/auth/login`) — akun
demo `mtx_t1_+11963+@yopmail.com` / `mtx_c1_+3756+@yopmail.com` (password
bersama ala matrixgen, lihat wacca-service `cmd/matrixgen/shared.go`).
Resep provisioning lengkap: login owner → `POST /register/tenant` (Bearer =
mode preauth, bila org belum jadi tenant) → buat outlet + item-service +
service-price → isi `dev.yaml`. Tiga koreksi flow ditemukan saat uji nyata
(lihat commit): wajib `verify-complete` sebelum final-price; baris selesai
TIDAK memajukan order (butuh `advance` → ready_pickup); konfirmasi COD hanya
sah di ready_pickup/delivering/completed.

**Uji ulang 18 Jul 2026 (`examples/wacca-order-branched`)**: 3 jalur hijau e2e
melawan backend lokal — COD 13/13, DIGITAL 13/13, tolak 3/3. Branched flow
dulu ketinggalan 2 koreksi di atas (verify-complete + advance) → sudah
ditambahkan; percabangan `pay_mode` dipindah ke SETELAH `advance→ready_pickup`
(bayar saat serah-terima). **Pembayaran digital** diuji nyata via step
`nPaySim`: `POST {{payment_base}}/api/v1/tools/doku-va/simulate-paid`
`{reference_id=order_id}` ke payment-service `:7282` (butuh fitur URL-absolut) —
men-settle charge VA lewat JALUR WEBHOOK DOKU yang sama dgn produksi. Catatan:
order digital bisa `completed` TANPA pembayaran ter-settle (payment async, tak
menggate penyelesaian order). Charge dibuat saat `add-payment-method` (metode
VA/QRIS), reference_id = order_id. account-service lokal di `:8874`, payment-
service `:7282`, wacca `:7281`; password demo `Test@123`.
Base URL dev WACCA bisa dilihat di `.env.dev` repo wacca-mobile (via VPN internal).
Catatan 16 Jul 2026 (sesi wacca): (1) kunci JWT account-service dev DIROTASI —
semua token lama invalid, minta token segar saat mau e2e; (2) path capture
`order_list_id` sudah dibetulkan ke `data.items.0.id` — diverifikasi langsung
dari `wacca-service app/controller/tenant/order/model.go` (field `items`,
BUKAN `order_lists`); body `{}` utk final-price & confirm-cod valid (opsional).

## Struktur repo

```
src/lib.rs            # re-export modul core (dipakai kedua bin)
src/config.rs         # schema flow.yaml + env file (serde_yaml)
src/flow.rs           # parse .mmd via flowmaid → DAG (steps topo-order, edges+cond, start, linear); `load_src` = dari teks di memori
src/code_check.rs     # validasi draft teks .mmd+.yaml (diagnosa per baris) + lokasi/kerangka `steps.<id>` utk editor kode
src/engine.rs         # runner: template/capture/assert/skip_if + choose_next (cabang)
src/graph_edit.rs     # hapus node/edge + validasi id utk editor GUI (flowmaid belum punya remove)
src/diagram.rs        # regen mermaid + classDef status → render_svg; preview server
src/runner_ui.rs      # state UI CLI (SVG live + print report)
src/interactive.rs    # loop next-next CLI (graph-walk, tanya cabang bernomor)
src/main.rs           # CLI clap (run/render, --auto deterministik)
src/bin/flowrun_gui.rs# desktop egui (semua UI; worker thread graph-walker)
examples/wacca-order/          # contoh linear 14 langkah (+ mock-env.yaml utk mock)
examples/wacca-order-branched/ # contoh bercabang (keputusan/terima-tolak, cod/digital)
examples/wacca-order-va/       # order + pembayaran VA digital LINEAR (+ flow-charge: berhenti di charge QRIS)
examples/*/flow.layout.yaml    # posisi node hasil drag (sidecar visual, di-commit)
tools/wacca_mock.py            # mock backend wacca (python stdlib) utk dev UI/demo
```

## Cara kerja cepat (dev)

```sh
cargo test                                   # 36 unit test
python3 tools/wacca_mock.py 18923 &          # mock backend (BUGGY=1 = simulasi regresi)
cargo run -- run -f examples/wacca-order/flow.mmd -c examples/wacca-order/flow.yaml \
  -e examples/wacca-order/mock-env.yaml --auto            # CLI e2e vs mock
cargo run --features gui --bin flowrun-gui -- \
  -f examples/wacca-order-branched/flow.mmd -c examples/wacca-order-branched/flow.yaml \
  -e examples/wacca-order/mock-env.yaml                   # desktop
```
Jalur cabang diganti tanpa mengubah graf: `--var keputusan=tolak`, `--var pay_mode=digital`.

## Keputusan desain penting (dan alasannya — jangan diulang debatnya)

- **Rust native, bukan web**: keputusan owner. Bonus: tanpa CORS (bukan fetch browser), `--auto` = test CI satu binary.
- **flowmaid sebagai library**: parse (`parser::parse_document` → `Document::Flowchart(Graph)`), layout+geometri (`scene::scene(&Graph)` → `SceneNode{x,y,w,h}`, `SceneEdge{bezier/waypoints}`), `render_svg`. `Graph.direction` bisa dioverride (LR/TD) sebelum `scene()`. Juga dipakai: `fold::scene_compact` (Ular), `Scene::hit_test` (pick), `scene::route_partial` (drag), `to_mermaid` (editor tulis ulang `.mmd`). Versi terpasang **0.38.0** (crates.io; 0.20.1 → 0.27.0 pada 21 Okt 2026, → 0.33.0 pada 3 Nov 2026, → 0.38.0 pada 10 Nov 2026 — semuanya CLI+GUI compile tanpa ubah kode, test hijau, smoke 3 contoh vs mock hijau). Sejak 0.38 edge flowchart digambar siku (ortogonal) dan jalur yang benar ada di `SceneEdge::waypoints`; `bezier` cuma fallback kasar — GUI memang sudah memprioritaskan `waypoints` (`scene_to_geometry`), jangan dibalik.
- **Lisensi GPL-3.0-or-later** — konsekuensi link ke flowmaid (GPL). Sadari ini bila mau relicense.
- **Layout Ular** = kebutuhan flowrun (sejak flowmaid ≥0.18 dikerjakan `fold::scene_compact`, bukan grid tangan lagi): layout berlapis (Sugiyama — flowmaid & mermaid.js sama) merender rantai linear sebagai pita panjang; serpentine melipatnya agar muat layar. Hanya valid utk graf linear (`Flow.linear`) — otomatis disembunyikan utk graf bercabang.
- **Semantik cabang**: kondisi di label edge (`var == nilai` / `!=`; `else`/kosong = fallback). Tepat satu true → jalan; ambigu → GUI bertanya, `--auto` FAIL (test tak boleh menebak). Satu jalur aktif; **fan-out paralel sengaja ditunda** (merge context vars ribet, kebutuhan belum nyata).
- **Graf wajib DAG** — siklus ditolak saat load (retry/loop = ranah engine, bukan graf).
- **Fail-fast token kosong** — token profil kosong dulunya lolos diam-diam sbg `Bearer ` (ditemukan saat demo); kini error sebelum flow jalan.
- **Node tanpa entry di flow.yaml** = langkah manual/visual-only (pause di interaktif, dilewati di auto). Dipakai utk langkah eksternal (mis. "Bayar QR/VA di gateway").

## Gotcha teknis (sudah kejeblos, jangan ulang)

- egui 0.29: `id_salt` (bukan `id_source`), `Rounding::same`, `smooth_scroll_delta`. eframe default-features off + `glow`,`default_fonts`. rfd 0.15 utk file dialog (ikut feature `gui`).
- reqwest 0.13: fitur TLS berubah — cukup `blocking,json` (rustls default). Blocking client TIDAK boleh dalam runtime tokio (kita tak pakai tokio sama sekali).
- Font label GUI HARUS mengikuti zoom penuh + fit-check (jangan kasih floor px — pernah bikin teks luber keluar node saat zoom-out).
- Test file temp wajib nama unik per test (cargo test paralel satu proses).
- `LayoutJob::simple` + `wrap.max_rows` + `halign=Center`, gambar via `painter.galley(pos, galley, color)` dgn pos = center − size/2.
- ~~flowmaid `scene.nodes[i]` sejajar `graph.nodes[i]`~~ — SUDAH TIDAK diandalkan: sejak commit `8ece20e` scene→step dipetakan **by id**. Jangan kembali ke asumsi indeks paralel.
- **`graph_edit` + index privat flowmaid**: `Graph` punya `index: HashMap` privat; `remove_node` menggeser posisi node → `node_index()` basi. WAJIB serialize→reparse (`to_mermaid` → `parse_document`) sesudah tiap mutasi struktural (`Editor::commit` melakukannya). Subgraph member belum di-reindex → hapus node dimatikan bila ada `subgraph`.
- **`save_flow_config` = canonical rewrite**: komentar/urutan/format asli `flow.yaml` HILANG saat editor VISUAL menyinkron `steps` (begitu juga `.mmd` via `to_mermaid`). Hanya terjadi saat delete/rename node yg punya entry. Editor kode (⌨ Code) TIDAK kena — ia menyimpan teks mentah; arahkan user ke sana bila komentar penting.
- **Error `flow::load` sengaja `map_err` + `{e:#}`, bukan `with_context`**: `with_context` menyembunyikan pesan akar di `Display` → test `rejects_cycle` (cek `"cyclic"`) gagal. Path ditambah oleh `load`, `load_src` tanpa path.
- **`Picker::reload_draft` MENIMPA token yang sudah diketik** → jangan dipanggil saat kembali dari editor kode; pakai `sync_profiles` (hanya menambah profil baru).
- **Tofu glyph (□)**: font default egui (Ubuntu-Light) TAK punya `→`(U+2192), `◇`(U+25C7), `⟳`(U+27F3), `⤢`(U+2922, tombol Fit), dst. Fix = `apply_fonts()` memuat **SEMUA** kandidat font sistem yang ada (bukan berhenti di font pertama!) sbg fallback — cakupan = GABUNGAN. Di macOS *Arial Unicode* (BMP luas) TAK punya sebagian panah spt ⤢ (Supplemental Arrows-B); *Apple Symbols* menutupnya. Cek cakupan codepoint via cmap sebelum pilih glyph. Teks Latin tetap font default.
- **Rata field egui**: JANGAN hitung lebar via `available_width() - N` per baris (nilainya bergeser → tak rata). Pakai `Layout::right_to_left` (tombol/ikon dikunci kanan, TextEdit `desired_width(available_width())` mengisi sisa). Kolom label: lebar seragam + `allocate_ui_with_layout(left_to_right)` agar kiri-rata. `collapsing` MENG-INDENT isinya → untuk field yg harus sejajar dgn luar, pakai toggle bool manual.
- **Widget klik dalam loop (egui)**: `Label`/tombol ber-`sense(click)` yang diulang dalam loop bisa BERTABRAKAN ID (auto-id) → klik satu nyasar ke widget lain (mis. klik entri log malah men-trigger tombol "expand all"). Fix: bungkus tiap iterasi dengan `ui.push_id(i, |ui| { ... })` agar tiap baris punya namespace ID sendiri.
- **String UI = English, komentar = Indonesia**: seluruh string yang TAMPIL ke user (GUI, `--help` clap, pesan error engine/flow/config) berbahasa Inggris. Komentar kode `//` tetap Indonesia. Kalau nambah string user-facing, tulis English; hati-hati tes yg assert substring pesan error (mis. `rejects_cycle` cek `"cyclic"`).

## Backlog (urutan saran)

1. **Bundle .app macOS** (icon + `cargo bundle`/skrip) — DITUNDA eksplisit oleh owner, kerjakan bila diminta.
2. ~~**Uji ke backend nyata**~~ ✅ SELESAI (17 Jul linear + 18 Jul branched COD/digital/tolak). Yg tersisa cuma refresh token tiap sesi (JWT dev umur ~2 jam).
3. Report **junit/json** untuk CI.
4. Step type **webhook-sim** (HMAC payment.paid) — untuk wacca sudah tercakup via step `simulate-paid` ke payment-service (pakai fitur URL-absolut); webhook-sim generik (HMAC dari flowrun sendiri) masih berguna utk provider lain.
5. Kondisi lebih kaya (`>`, `<`, `contains`, dot-path di kiri), capture dari header/status.
6. Loop/retry (polling sampai kondisi — mis. tunggu `paid`) tanpa merusak DAG visual.
7. Editor graf: ✅ sebagian (topologi + drag di layar run). Sisa: drag-reposisi di layar `Editor`, dukung hapus node ber-`subgraph`, pertahankan komentar `flow.yaml` saat sinkron visual (editor kode sudah jadi jalan alternatif yg menjaga komentar). Editor kode: belum ada undo lintas-save, find/replace, autocomplete id node.

## Konvensi repo

- Commit message: pendek, fokus **kenapa** (bukan apa). Tanpa footer Co-Authored-By.
- Jangan pernah commit token/host internal: env file (`dev.yaml`, `*-env.yaml` kecuali `env.sample.yaml`/`mock-env.yaml` dummy) sudah di-.gitignore — pertahankan.
- `cargo test` wajib hijau sebelum push; fitur GUI di belakang feature flag `gui` agar CLI tetap ramping.
