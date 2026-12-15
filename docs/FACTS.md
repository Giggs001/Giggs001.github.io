# Facts

The only source of facts for the site. Copied from Gideon's CV; keep numbers exactly as written here.

## Who

- Name: Gideon Ebuka Okolie
- Location: Lagos, Nigeria (WAT, UTC+1)
- Education: B.Sc. Systems Engineering, University of Lagos, First Class (CGPA 4.52/5.00), Sept 2026
- Current role: Research Software Developer, University of Lagos (Linguistics Corpus Project), Sept 2026 to present
- Summary: Systems Engineering graduate who builds Python/FastAPI backends, hardware-in-the-loop simulation harnesses, grounded ASR/LLM pipelines, offline NLP desktop tools, and C++/WebAssembly web applications.
- Languages: English and Igbo (native), French (intermediate)

## Contact

- Email: giggs1803@gmail.com
- GitHub: https://github.com/Giggs001
- LinkedIn: https://www.linkedin.com/in/gideon-okolie-ebuka
- Phone: do not publish

## Selected work

### Skyrim Multimodal Route Planner (Oct 2026 to Nov 2026)

- Live: https://skyrim-route-planner.giggs.workers.dev
- Terrain-aware route planner for foot, horseback and carriage travel across a 2000x2000 heightmap and biome grid with about 400 named locations.
- Core pathfinding router written in C++ and compiled to WebAssembly, running in a browser Web Worker, with automated parity checks against a reference Python router.
- Regression-tested against a 310-route ground-truth baseline.
- Preact, Vite and Leaflet front end, deployed on Cloudflare Workers.
- A Worker endpoint (Cloudflare Turnstile verified) turns bug reports pinned on the map into structured GitHub Issues.

### Backend Developer Intern, Brandcery Group (May 2025 to Oct 2025)

- Built Python/FastAPI microservices for Wakarri (transport booking) and Ouul (multi-tenant enterprise social, events and B2B marketplace) using PostgreSQL, SQLAlchemy 2.0 and Alembic.
- Wrote a multi-tenant role-based access control system (JWT, bcrypt, tenant-aware OAuth2).
- Integrated Paystack payments, Prembly KYC, Eventbrite OAuth2 and Redis rate limiting.
- Cut authenticated API response times by about 70% by replacing an N+1 RBAC permission-check loop with a single SQLAlchemy joinedload query.

### native_corpus, University of Lagos (Sept 2026 to present)

- An offline Python, FastAPI, SQLite, and WebView2 desktop concordance tool and text-cleaning pipeline for low-resource Igbo manuscripts, built with a linguistics faculty researcher.
- Reconstructs tone marks from PDFs at character level (pypdfium2/PDFium) and enforces Unicode NFC normalization.
- Append-only SHA-256 provenance ledger (runs.jsonl) with Git pre-commit and CI checks that keep restricted manuscripts out of the repository.
- Windows (PyInstaller + Inno Setup) and macOS installers.

### Smart BSF Breeding System, undergraduate thesis (2026)

- Ran unmodified ESP32-S3 firmware in Wokwi, extended with 7 custom C/WebAssembly peripheral chips, coupled to a 6-domain thermal-moisture model and biological growth ODEs.
- Validated the same firmware on physical ESP32-S3 silicon over a 126-vector branch-coverage sweep and a full 42-day lifecycle: 109,560 request-response exchanges, 3.32 ms p50 latency, zero unrecovered failures.
- Surfaced real-silicon defects missed in emulation, including watchdog resets with absent sensors and silent USB-JTAG TX frame drops.
