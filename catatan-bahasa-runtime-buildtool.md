# Catatan: Bahasa, Runtime & Build Tool

## Konsep Dasar

- **Bahasa** → aturan main / bahan baku kode
- **Runtime** → yang menjalankan kode (tanpa runtime, kode cuma teks mati)
- **Build Tool** → penerjemah (opsional, cuma perlu kalau runtime gak ngerti kode aslinya)
- **Package Manager** → alat install library/dependency
- **Compiler** → compile kode jadi bentuk lain sebelum dijalanin

---

## Per Bahasa

### JavaScript
- **Rumah:** Web (frontend & backend)
- **Runtime:** Browser (Chrome/Firefox), Node.js, Deno, Bun
- **Build Tool:** Vite, Webpack, esbuild (opsional — cuma wajib kalau pake JSX, TypeScript, dll)
- **Package Manager:** npm, yarn, pnpm
- **Catatan:** JS murni gak perlu build tool. Yang butuh itu framework kayak React (JSX) dan TypeScript

### PHP
- **Rumah:** Web backend
- **Runtime:** Zend Engine (lewat PHP-FPM + Apache/Nginx)
- **Build Tool:** Gak perlu — langsung di-interpret
- **Package Manager:** Composer
- **Framework:** Laravel, CodeIgniter, Symfony

### Python
- **Rumah:** Data Science, AI/ML, scripting, automation
- **Runtime:** CPython, PyPy
- **Build Tool:** Gak perlu untuk development biasa. Ada PyInstaller (buat bikin .exe, tapi bukan keunggulannya)
- **Package Manager:** pip
- **Framework:** Django, FastAPI, Flask

### Java
- **Rumah:** Enterprise/backend besar, Android (legacy)
- **Runtime:** JVM (Java Virtual Machine)
- **Build Tool:** Maven, Gradle (wajib, ngurus compile + dependency + packaging)
- **Compiler:** javac (compile ke bytecode → dijalanin JVM)
- **Package Manager:** Maven/Gradle (sekaligus build tool)

### Go (Golang)
- **Rumah:** Backend, CLI tools, microservices
- **Runtime:** Gak perlu — compile langsung jadi binary executable
- **Build Tool/Compiler:** `go build` (bawaan)
- **Catatan:** Hasilnya file binary yang bisa langsung jalan tanpa install apa-apa

### C# (C Sharp)
- **Rumah:** Desktop app, game (Unity), enterprise backend
- **Runtime:** .NET CLR (Common Language Runtime)
- **Build Tool:** MSBuild, dotnet CLI
- **Catatan:** Bahasa utama buat bikin app Windows dan game Unity

### Rust
- **Rumah:** System programming, CLI tools, performa tinggi
- **Runtime:** Gak perlu — compile jadi binary (kayak Go)
- **Build Tool:** Cargo (sekaligus package manager)

---

## Pola Umum

- Gak semua bahasa butuh build tool. PHP, Python → langsung jalan
- JavaScript unik karena build tool jadi kebutuhan sehari-hari (gara-gara JSX, TS, dll)
- Ada bahasa yang runtime-nya sekaligus ngerti bahasanya langsung (PHP, Python)
- Ada bahasa yang wajib compile dulu baru bisa dijalanin (Java, Go, Rust)

## Ingat!

- Browser cuma ngerti 3 hal: **HTML, CSS, JavaScript**
- Build tool tugasnya translate kode jadi 3 hal itu
- Node.js itu **runtime**, bukan build tool. Vite/Webpack yang build tool, mereka jalan di atas Node.js
