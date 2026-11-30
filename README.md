# ShellSnap

**Train your command line, one snap a day.**  
*Latih kemampuan command-line Anda, satu langkah setiap hari.*

> 🌐 **Language / Bahasa:** [English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

---

<a name="english"></a>
## 🇬🇧 English

ShellSnap is a lightweight, single-file CLI tool for practising command-line
skills — bash, git, docker and networking — through two modes:

- **quiz** — pure recall: read a question, type the answer, get the correct
  command back with a one-sentence explanation.
- **drill** — hands-on practice: type a real shell command and watch it run
  inside a sandboxed, throwaway directory.

It runs locally, needs **no Docker** and **no third-party Python packages**
(stdlib only), and is **safe by default**: drill commands pass through a
layered safety gate before anything executes.

- Python: 3.10+ (developed on 3.12)
- Platforms: Linux and macOS (Windows/WSL untested)
- Dependencies: none (pytest is only needed to run the test suite)

---

### Install

#### Run from source (recommended for the MVP)

```bash
git clone <your-repo-url> shellsnap && cd shellsnap
python3 shellsnap.py --help
```

That's it — no installation step.

#### Optional: pipx / pip

An experimental `pyproject.toml` is included. It packages the CLI plus the
bundled `data/` and `locales/` resources:

```bash
pipx install .
shellsnap --help
```

The supported path for the MVP is running `python3 shellsnap.py` from the
repository.

---

### Quickstart

```console
$ python3 shellsnap.py init
✅ created  cards.json
✅ created  progress.json
✅ created  config.json
ShellSnap is ready at /home/you/.shellsnap

$ python3 shellsnap.py quiz
┌─ [bash · beginner] ──────────────────────────────┐
│ Which command lists files in the current         │
│ directory, including hidden files?               │
└──────────────────────────────────────────────────┘
Type your answer, then Enter. :s skip · :q quit
> ls -a
✅ Correct
💡 ls lists directory contents; the -a flag also shows hidden dotfiles like .bashrc.

$ python3 shellsnap.py drill
┌─ [bash · beginner] ──────────────────────────────┐
│ 📝 Task: Show the contents of notes.txt          │
│                                                  │
│ Sandbox files: notes.txt                         │
└──────────────────────────────────────────────────┘
Type a shell command, then Enter. :s skip · :q quit
$ cat notes.txt
⚙️ Running in sandbox...
✅ Success (exit 0)
   hello shellsnap
   this is line two
💡 cat prints a whole file. head and tail show just the beginning or end.
Score: 1/1 (100%)

$ python3 shellsnap.py stats
Your stats
Category  Correct  Wrong  Accuracy
────────  ───────  ─────  ────────
git       1        3      25%
bash      8        2      80%

⚡ Daily streak: 3 day(s)
💡 Weakest card: git-007 (0%)
```

Cards you answer correctly come back later — ShellSnap schedules review with
a spaced-repetition algorithm (see *The scheduler* below). `shellsnap review`
quizzes only what is due today.

---

### Commands

| Command | What it does |
| --- | --- |
| `init` | Create `~/.shellsnap/` with `cards.json`, `progress.json`, `config.json` |
| `quiz [--category C]` | Recall practice; type answers from memory |
| `drill [--category C]` | Practice real commands in the sandbox |
| `review [--category C]` | Quiz only the cards due today |
| `stats` | Accuracy per category, weakest first, plus daily streak |
| `add [FILE\|-]` | Validate and add card(s) from a JSON file or stdin |
| `import FILE` | Merge card(s) from a JSON file into your deck |
| `export [--out FILE]` | Print or save your deck as JSON |
| `reset [--hard] [--yes]` | Clear progress; `--hard` also restores the deck and config |
| `config set KEY VALUE` | Change a setting |
| `config get [KEY]` | Read one or all settings |
| `version` | Print the ShellSnap version |
| `help` | Full help and examples |

#### Global flags (put them *before* the command)

| Flag | Effect |
| --- | --- |
| `--no-color` | Disable ANSI colors (also honours the `NO_COLOR` env var; colors auto-disable when stdout is not a TTY) |
| `--quiet` | Minimal output, no boxes |
| `--json` | Machine-readable JSON output for `init`, `stats`, `config get`, `version`, and session summaries |
| `--limit N` | Max cards per session |
| `--shuffle / --no-shuffle` | Shuffle cards (default comes from config) |
| `--locale {en,id}` | UI language, overrides config |

Session flags `--category`, `--limit` and `--shuffle/--no-shuffle` can also
be used directly on `quiz`, `drill` and `review`.

#### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | User error (not initialised, bad config value, unreadable JSON) |
| `2` | Safety/validation rejection (e.g. every drill command in the session was rejected) |
| `3` | Sandbox failure (a command timed out) |
| `130` | Interrupted with Ctrl+C — partial progress is already saved |

Sessions save progress after **every** answered card, so Ctrl+C never loses
work. Inside a session: `:s` skips a card, `:q` quits.

---

### The safety model

Drill commands never run in your real shell. Before anything executes, the
command must pass all of these layers:

1. **Blocklist regexes** over the full command line: `sudo`, `su`, fork
   bombs (`:(){ :|:& };:`), `curl … | sh`, writes to `/dev/`, `dd`, `mkfs`,
   `shutdown`/`reboot`, `git clone/push/remote add`, redirects into
   `.bashrc`/`.zshrc`/`.profile`/`.ssh`, `chmod 777 /`, …
2. **Interpreter rejection**: `bash`, `sh`, `zsh`, `python`, `perl`,
   `node`, `eval`, `source`, `.` as first token, backticks, `$(` and `${`
   are rejected outright.
3. **Per-segment whitelist**: the command is split on `&&`, `||`, `;`, `&`,
   `|` and newlines; the first token of *every* segment (after stripping
   leading `FOO=bar` assignments) must be in the whitelist — 30 read-only
   or tempdir-friendly tools such as `ls`, `cat`, `grep`, `find`, `sort`,
   `awk`, `sed`, `git`, …
4. **Isolation**: execution happens in a fresh `shellsnap_*` tempdir used
   as `cwd`, `HOME` and `TMPDIR`, with a minimal environment. A temporary
   git identity and `init.defaultBranch = main` are injected via
   `GIT_CONFIG_GLOBAL` so offline git drills work immediately.
5. **Timeout** (default 5 s, configurable): the whole process group is
   killed.
6. **Cleanup**: the tempdir is always removed in a `finally` block —
   success, failure or timeout.

Rejections happen **before** execution and are shown as
`⛔ Rejected: dangerous pattern detected: /…/`. A rejected attempt is
recorded as a wrong answer (safety is part of the training).

#### Known limitations

- ShellSnap is **not** a Docker/VM substitute for multi-user or classroom
  machines: the whitelist blocks the dangerous classics, but only real
  isolation (containers, VMs) protects a shared host. For self-study on
  your own laptop it is designed to be safe.
- Network-touching commands (`ping`, `curl`, `dig`) and `docker` are **not
  whitelisted**, so the docker and network decks are quiz-only (memorise
  flags and outputs). `git clone/push` are blocked by the blocklist to keep
  drills offline.
- Redirects to `/dev/` (including the harmless `>/dev/null`) are blocked by
  the same rule that blocks `/dev/sda` writes.
- Quoted strings containing separators (`echo "a|b"`) are split naively and
  will be rejected — safe by default, but strict.

---

### Card format

Decks are JSON arrays. A **quiz card**:

```json
{
  "id": "bash-001",
  "category": "bash",
  "level": "beginner",
  "type": "quiz",
  "locale": "en",
  "question": "Which command lists files, including hidden ones?",
  "answer": "ls -a",
  "validation": {"mode": "normalized"},
  "explanation": "ls lists directory contents; -a also shows dotfiles."
}
```

A **drill card** (seed files are created inside the sandbox before your
command runs):

```json
{
  "id": "bash-002",
  "category": "bash",
  "level": "beginner",
  "type": "drill",
  "locale": "en",
  "task": "Show the contents of notes.txt on screen.",
  "command": "cat notes.txt",
  "seed": {"notes.txt": "hello shellsnap\n"},
  "validation": {"mode": "output", "expected_output": "hello shellsnap"},
  "explanation": "cat prints a whole file."
}
```

#### Validation modes

| Mode | Used by | Passes when |
| --- | --- | --- |
| `exact` | quiz | response equals `answer` (whitespace-normalised) |
| `normalized` | quiz | response equals `answer` case-insensitively, whitespace collapsed |
| `regex` | quiz | response **fully** matches `validation.pattern` (`re.fullmatch`) |
| `text+exit` | drill | typed command contains `validation.expected_text` (canonical compare) **and** exit code 0 |
| `output` | drill | exit code 0 **and** `validation.expected_output` appears in stdout |

`output` is the friendliest drill mode: any correct approach passes
(`grep 404 access.log`, `cat access.log | grep 404`, …).

#### i18n

Every card carries `locale: "en" | "id"`. Selection puts cards matching the
active locale first and fills the rest with English cards (fallback), so a
deck never becomes empty. UI strings live in `locales/en.json` and
`locales/id.json`; the language comes from `config locale`, overridden by
`--locale id`.

---

### The scheduler

ShellSnap uses a binary-feedback variant of SM-2 (spaced repetition):

- correct: streak +1, ease +0.1 (max 3.0); interval ladder
  `1 → 6 → round(interval × ease)` days;
- wrong: streak and interval reset to 1, ease −0.2, **floor 1.3**;
- `due_at` = today + interval. Cards answered correctly come back after the
  interval; `shellsnap review` shows everything due today.

---

### Storage & configuration

Everything lives in `~/.shellsnap/` (`SHELLSNAP_HOME` overrides the
location — handy for tests):

| File | Purpose |
| --- | --- |
| `cards.json` | Your editable deck (copied from the bundled decks by `init`) |
| `progress.json` | Per-card SRS entries + daily streak |
| `config.json` | Your settings, merged over `config.default.json` |

Writes are atomic (`.tmp` + rename). A corrupt JSON file is backed up as
`*.bak` and replaced with fresh defaults instead of crashing.

| Key | Default | Notes |
| --- | --- | --- |
| `color` | `true` | ANSI colors on TTYs |
| `locale` | `"en"` | `"en"` or `"id"` |
| `srs` | `"sm2"` | only SM-2 is implemented |
| `shuffle` | `true` | shuffle session cards |
| `timeout_seconds` | `5` | sandbox timeout |
| `whitelist` | 30 commands | first-token whitelist per segment |
| `blocklist_regex` | 13 patterns | rejected before execution |

---

### Development

```bash
python3 -m pytest -q                         # run the test suite
python3 -m pytest -q --cov=core              # coverage (needs pytest-cov)
python3 shellsnap.py version                 # ShellSnap v0.1.0
```

Layout:

```
shellsnap/
├── shellsnap.py          entry point + argparse dispatcher
├── core/
│   ├── storage.py        paths, atomic JSON IO, config merge
│   ├── validator.py      exact/normalized/regex/text+exit/output
│   ├── scheduler.py      SM-2 (ease floor 1.3, 1 → 6 → interval×ease)
│   ├── sandbox.py        tempdir + seeding + whitelist/blocklist exec
│   ├── cards.py          load/validate/select cards (locale-aware)
│   ├── progress.py       progress store, due logic, stats
│   ├── i18n.py           en/id string tables
│   └── ui.py             ANSI panels, tables, symbols
├── data/cards.{bash,git,docker,network}.json
├── locales/{en,id}.json
├── tests/                pytest suite (no network, no real HOME writes)
├── config.default.json
├── pyproject.toml        optional packaging (pipx)
└── README.md
```

Style: PEP 8, Google-style docstrings, snake_case, UPPER_SNAKE constants,
Conventional Commits, English user-facing strings.

---
---

<a name="bahasa-indonesia"></a>
## 🇮🇩 Bahasa Indonesia

ShellSnap adalah alat CLI (*command-line interface*) ringan dalam satu file untuk melatih keterampilan *command-line* — meliputi **bash, git, docker, dan jaringan (networking)** — melalui dua mode latihan:

- **quiz** — hafalan dan ingatan murni: baca pertanyaan, ketik jawabannya, dan dapatkan perintah yang benar beserta penjelasan singkat satu kalimat.
- **drill** — praktik langsung (*hands-on*): ketik perintah *shell* sungguhan dan lihat hasilnya dijalankan di dalam direktori sementara (*sandbox*) yang terisolasi.

Alat ini berjalan secara lokal, **tidak memerlukan Docker**, dan **tanpa paket Python pihak ketiga** (hanya menggunakan pustaka standar/stdlib Python), serta **aman secara bawaan (*safe by default*)**: setiap perintah *drill* melewati lapisan gerbang keamanan sebelum dieksekusi.

- **Python:** 3.10+ (dikembangkan pada versi 3.12)
- **Platform:** Linux dan macOS (Windows/WSL belum diuji)
- **Dependensi:** Tidak ada (`pytest` hanya diperlukan untuk menjalankan *test suite*)

---

### Instalasi

#### Jalankan langsung dari *source* (direkomendasikan untuk MVP)

```bash
git clone <url-repo-anda> shellsnap && cd shellsnap
python3 shellsnap.py --help
```

Selesai — tidak perlu langkah instalasi tambahan.

#### Opsional: pipx / pip

File `pyproject.toml` eksperimental telah disertakan untuk mengemas CLI beserta sumber daya `data/` dan `locales/`:

```bash
pipx install .
shellsnap --help
```

Cara utama yang didukung untuk MVP ini adalah menjalankan `python3 shellsnap.py` langsung dari direktori repositori.

---

### Mulai Cepat (Quickstart)

```console
$ python3 shellsnap.py init
✅ created  cards.json
✅ created  progress.json
✅ created  config.json
ShellSnap is ready at /home/you/.shellsnap

$ python3 shellsnap.py quiz
┌─ [bash · beginner] ──────────────────────────────┐
│ Which command lists files in the current         │
│ directory, including hidden files?               │
└──────────────────────────────────────────────────┘
Type your answer, then Enter. :s skip · :q quit
> ls -a
✅ Correct
💡 ls lists directory contents; the -a flag also shows hidden dotfiles like .bashrc.

$ python3 shellsnap.py drill
┌─ [bash · beginner] ──────────────────────────────┐
│ 📝 Task: Show the contents of notes.txt          │
│                                                  │
│ Sandbox files: notes.txt                         │
└──────────────────────────────────────────────────┘
Type a shell command, then Enter. :s skip · :q quit
$ cat notes.txt
⚙️ Running in sandbox...
✅ Success (exit 0)
   hello shellsnap
   this is line two
💡 cat prints a whole file. head and tail show just the beginning or end.
Score: 1/1 (100%)

$ python3 shellsnap.py stats
Your stats
Category  Correct  Wrong  Accuracy
────────  ───────  ─────  ────────
git       1        3      25%
bash      8        2      80%

⚡ Daily streak: 3 day(s)
💡 Weakest card: git-007 (0%)
```

Kartu yang Anda jawab dengan benar akan muncul kembali di kemudian hari — ShellSnap menjadwalkan ulang latihan menggunakan algoritma *spaced-repetition* (lihat bagian *Penjadwal / The scheduler* di bawah). Perintah `shellsnap review` hanya menguji kartu yang jatuh tempo hari ini.

---

### Daftar Perintah

| Perintah | Fungsi |
| --- | --- |
| `init` | Membuat direktori `~/.shellsnap/` berisi `cards.json`, `progress.json`, dan `config.json` |
| `quiz [--category C]` | Latihan ingatan; ketik jawaban dari memori |
| `drill [--category C]` | Praktik perintah sungguhan di dalam *sandbox* |
| `review [--category C]` | Menguji kartu yang hanya jatuh tempo hari ini |
| `stats` | Menampilkan akurasi per kategori (dari yang terlemah) serta *daily streak* |
| `add [FILE\|-]` | Memvalidasi dan menambahkan kartu dari file JSON atau *stdin* |
| `import FILE` | Menggabungkan kartu dari file JSON ke dalam dek Anda |
| `export [--out FILE]` | Mencetak atau menyimpan dek Anda sebagai file JSON |
| `reset [--hard] [--yes]` | Menghapus progres; `--hard` juga mengembalikan dek dan konfigurasi awal |
| `config set KEY VALUE` | Mengubah pengaturan |
| `config get [KEY]` | Membaca satu atau seluruh pengaturan |
| `version` | Menampilkan versi ShellSnap |
| `help` | Menampilkan bantuan lengkap beserta contoh |

#### Flag Global (letakkan *sebelum* perintah utama)

| Flag | Efek |
| --- | --- |
| `--no-color` | Menonaktifkan warna ANSI (juga mendukung variabel lingkungan `NO_COLOR`; warna otomatis mati jika *stdout* bukan TTY) |
| `--quiet` | Output minimal, tanpa kotak bingkai |
| `--json` | Output JSON yang mudah dibaca mesin untuk `init`, `stats`, `config get`, `version`, dan ringkasan sesi |
| `--limit N` | Batas maksimal kartu per sesi |
| `--shuffle / --no-shuffle` | Mengacak urutan kartu (bawaan mengikuti `config`) |
| `--locale {en,id}` | Bahasa antarmuka (UI), menimpa pengaturan di `config` |

Flag sesi seperti `--category`, `--limit`, dan `--shuffle/--no-shuffle` juga dapat digunakan langsung setelah perintah `quiz`, `drill`, maupun `review`.

#### Kode Keluar (Exit Codes)

| Kode | Arti |
| --- | --- |
| `0` | Berhasil |
| `1` | Kesalahan pengguna (belum diinisialisasi, nilai konfigurasi salah, JSON tidak terbaca) |
| `2` | Penolakan keamanan/validasi (misal: semua perintah *drill* dalam sesi ditolak) |
| `3` | Kegagalan *sandbox* (perintah melebihi batas waktu / *timeout*) |
| `130` | Dihentikan dengan `Ctrl+C` — progres sementara sudah tersimpan |

Setiap sesi menyimpan progres **setelah setiap kartu dijawab**, sehingga menekan `Ctrl+C` tidak akan menghilangkan hasil latihan Anda. Di dalam sesi: ketik `:s` untuk melewati kartu (*skip*), dan `:q` untuk keluar (*quit*).

---

### Model Keamanan (The Safety Model)

Perintah *drill* tidak pernah dijalankan di *shell* asli Anda. Sebelum dieksekusi, perintah harus lolos dari seluruh lapisan pemeriksaan berikut:

1. **Regex Daftar Hitam (Blocklist)** pada keseluruhan baris perintah: memblokir `sudo`, `su`, *fork bombs* (`:(){ :|:& };:`), `curl … | sh`, penulisan ke `/dev/`, `dd`, `mkfs`, `shutdown`/`reboot`, `git clone/push/remote add`, pengalihan (*redirect*) ke `.bashrc`/`.zshrc`/`.profile`/`.ssh`, `chmod 777 /`, dll.
2. **Penolakan Interpreter**: `bash`, `sh`, `zsh`, `python`, `perl`, `node`, `eval`, `source`, `.` sebagai token pertama, *backticks*, `$(` dan `${` langsung ditolak.
3. **Daftar Putih Per-Segmen (Per-segment Whitelist)**: perintah dipecah berdasarkan `&&`, `||`, `;`, `&`, `|`, dan baris baru; token pertama dari *setiap* segmen (setelah menghapus penetapan variabel awal seperti `FOO=bar`) harus ada di dalam *whitelist* — berisi 30 alat baca-saja atau aman untuk direktori sementara seperti `ls`, `cat`, `grep`, `find`, `sort`, `awk`, `sed`, `git`, dll.
4. **Isolasi**: eksekusi berlangsung di dalam direktori sementara `shellsnap_*` yang baru, yang dijadikan sebagai `cwd`, `HOME`, dan `TMPDIR` dengan variabel lingkungan minimal. Identitas Git sementara dan `init.defaultBranch = main` disuntikkan melalui `GIT_CONFIG_GLOBAL` agar latihan Git *offline* langsung berjalan lancar.
5. **Batas Waktu (Timeout)** (bawaan 5 detik, dapat diatur): seluruh grup proses akan dihentikan paksa jika melewati batas waktu.
6. **Pembersihan (Cleanup)**: direktori sementara selalu dihapus di dalam blok `finally` — baik saat perintah berhasil, gagal, maupun *timeout*.

Penolakan terjadi **sebelum** eksekusi dan ditampilkan sebagai `⛔ Rejected: dangerous pattern detected: /…/`. Percobaan yang ditolak akan dicatat sebagai jawaban salah (kesadaran keamanan adalah bagian dari latihan).

#### Keterbatasan yang Diketahui

- ShellSnap **bukanlah** pengganti Docker/VM untuk mesin *multi-user* atau ruang kelas bersama: *whitelist* memang memblokir perintah berbahaya yang umum, namun hanya isolasi tingkat sistem nyata (kontainer, VM) yang dapat melindungi *host* bersama. Alat ini dirancang aman untuk belajar mandiri di laptop pribadi Anda.
- Perintah yang menyentuh jaringan (`ping`, `curl`, `dig`) serta `docker` **tidak masuk dalam whitelist**, sehingga dek *docker* dan *network* hanya tersedia dalam mode *quiz* (menghafal *flag* dan output). Perintah `git clone/push` juga diblokir agar latihan Git tetap berjalan *offline*.
- Pengalihan (*redirect*) ke `/dev/` (termasuk `>/dev/null` yang tidak berbahaya) ikut diblokir oleh aturan yang sama yang mencegah penulisan ke `/dev/sda`.
- String ber tanda kutip yang berisi pemisah perintah (seperti `echo "a|b"`) akan dipecah secara sederhana dan otomatis ditolak — ketat demi keamanan bawaan.

---

### Format Kartu (Card Format)

Dek disimpan dalam bentuk *array* JSON. Contoh **kartu kuis (`quiz`)**:

```json
{
  "id": "bash-001",
  "category": "bash",
  "level": "beginner",
  "type": "quiz",
  "locale": "en",
  "question": "Which command lists files, including hidden ones?",
  "answer": "ls -a",
  "validation": {"mode": "normalized"},
  "explanation": "ls lists directory contents; -a also shows dotfiles."
}
```

Contoh **kartu praktik (`drill`)** (file *seed* dibuat di dalam *sandbox* sebelum perintah Anda berjalan):

```json
{
  "id": "bash-002",
  "category": "bash",
  "level": "beginner",
  "type": "drill",
  "locale": "en",
  "task": "Show the contents of notes.txt on screen.",
  "command": "cat notes.txt",
  "seed": {"notes.txt": "hello shellsnap\n"},
  "validation": {"mode": "output", "expected_output": "hello shellsnap"},
  "explanation": "cat prints a whole file."
}
```

#### Mode Validasi

| Mode | Digunakan oleh | Lulus apabila |
| --- | --- | --- |
| `exact` | quiz | Jawaban sama persis dengan `answer` (spasi dinormalisasi) |
| `normalized` | quiz | Jawaban sama dengan `answer` tanpa memedulikan huruf besar/kecil, spasi diringkas |
| `regex` | quiz | Jawaban cocok **sepenuhnya** dengan pola `validation.pattern` (`re.fullmatch`) |
| `text+exit` | drill | Perintah yang diketik mengandung `validation.expected_text` (perbandingan kanonik) **dan** *exit code* `0` |
| `output` | drill | *Exit code* `0` **dan** teks `validation.expected_output` muncul di *stdout* |

Mode `output` adalah mode *drill* yang paling fleksibel: pendekatan perintah apa pun yang menghasilkan output benar akan dianggap lulus (misalnya `grep 404 access.log` atau `cat access.log | grep 404`).

#### Internasionalisasi (i18n)

Setiap kartu memiliki atribut `locale: "en" | "id"`. Sistem seleksi akan memprioritaskan kartu yang sesuai dengan bahasa aktif Anda terlebih dahulu, lalu melengkapi sisanya dengan kartu berbahasa Inggris sebagai cadangan (*fallback*), sehingga dek tidak akan pernah kosong. Teks antarmuka (UI) tersimpan di `locales/en.json` dan `locales/id.json`; bahasa diatur melalui `config locale`, dan dapat ditimpa menggunakan flag `--locale id`.

---

### Penjadwal (The Scheduler)

ShellSnap menggunakan varian umpan balik biner dari algoritma **SM-2** (*spaced repetition*):

- **Jawaban benar:** *streak* `+1`, nilai *ease* `+0.1` (maksimal `3.0`); tangga interval hari: `1 → 6 → round(interval × ease)`;
- **Jawaban salah:** *streak* dan interval diatur ulang menjadi `1`, nilai *ease* `−0.2`, dengan **batas bawah (floor) `1.3`**;
- `due_at` = hari ini + interval. Kartu yang dijawab benar akan muncul kembali setelah masa interval berakhir; jalankan `shellsnap review` untuk melatih semua kartu yang jatuh tempo hari ini.

---

### Penyimpanan & Konfigurasi

Seluruh data pengguna disimpan di `~/.shellsnap/` (variabel lingkungan `SHELLSNAP_HOME` dapat digunakan untuk mengubah lokasi ini — sangat berguna saat pengujian):

| File | Kegunaan |
| --- | --- |
| `cards.json` | Dek kartu Anda yang dapat diedit (disalin dari dek bawaan saat menjalankan `init`) |
| `progress.json` | Catatan SRS per kartu + data *daily streak* |
| `config.json` | Pengaturan Anda, digabungkan di atas `config.default.json` |

Proses penulisan file dilakukan secara atomik (`.tmp` + *rename*). Jika terjadi kerusakan pada file JSON, file tersebut akan dicadangkan sebagai `*.bak` dan diganti dengan pengaturan bawaan baru agar aplikasi tidak *crash*.

| Kunci (Key) | Bawaan (Default) | Catatan |
| --- | --- | --- |
| `color` | `true` | Warna ANSI pada terminal TTY |
| `locale` | `"en"` | Pilihan `"en"` atau `"id"` |
| `srs` | `"sm2"` | Saat ini hanya algoritma SM-2 yang diimplementasikan |
| `shuffle` | `true` | Mengacak kartu dalam setiap sesi |
| `timeout_seconds` | `5` | Batas waktu eksekusi *sandbox* (detik) |
| `whitelist` | 30 perintah | Daftar putih token pertama per segmen perintah |
| `blocklist_regex` | 13 pola | Pola berbahaya yang ditolak sebelum eksekusi |

---

### Pengembangan (Development)

```bash
python3 -m pytest -q                         # jalankan test suite
python3 -m pytest -q --cov=core              # cek cakupan tes (membutuhkan pytest-cov)
python3 shellsnap.py version                 # ShellSnap v0.1.0
```

Struktur Direktori:

```
shellsnap/
├── shellsnap.py          titik masuk (entry point) + dispatcher argparse
├── core/
│   ├── storage.py        jalur file, IO JSON atomik, penggabungan config
│   ├── validator.py      validasi exact/normalized/regex/text+exit/output
│   ├── scheduler.py      algoritma SM-2 (ease floor 1.3, 1 → 6 → interval×ease)
│   ├── sandbox.py        tempdir + seeding + eksekusi whitelist/blocklist
│   ├── cards.py          muat/validasi/pilih kartu (mendukung locale)
│   ├── progress.py       penyimpanan progres, logika jatuh tempo, statistik
│   ├── i18n.py           tabel string bahasa en/id
│   └── ui.py             panel ANSI, tabel, dan simbol
├── data/cards.{bash,git,docker,network}.json
├── locales/{en,id}.json
├── tests/                test suite pytest (tanpa jaringan, tanpa menulis ke HOME asli)
├── config.default.json
├── pyproject.toml        pemaketan opsional (pipx)
└── README.md
```

Gaya Penulisan Kode: PEP 8, *docstring* bergaya Google, `snake_case`, konstanta `UPPER_SNAKE`, *Conventional Commits*, serta string antarmuka pengguna dalam bahasa Inggris.
