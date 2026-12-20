```markdown
# Boron

Boron is an early-stage, minimalist collaborative study and shared note-taking web application designed for students and small study groups. It focuses on clean typography, structured notes, and low-friction collaboration without enterprise bloat.

> **Status:** Active early development (v0.1.0-alpha). Features, APIs, and schemas may change.

## Key Features

- **Shared Study Notes:** Create, organize, and revisit collaborative notes with peers.
- **Topic & Session Grouping:** Keep notes aligned with subjects, exams, or study sessions.
- **Minimalist Workspace:** Distraction-free layout inspired by tactile paper and Swiss typography.
- **Contributor-Friendly Structure:** Clear separation of UI, data layer, and documentation for early contributors.

## Planned Roadmap

- [ ] Real-time sync and conflict handling for shared notes
- [ ] Markdown / rich-text formatting with tags and search
- [ ] Study checklists and revision status per topic
- [ ] Role-based permissions (read-only vs. editor)
- [ ] Export to Markdown / PDF

## Getting Started

### Prerequisites

- Node.js (LTS recommended) and npm / pnpm / yarn
- A Git client

### Installation

```bash
git clone [https://github.com/](https://github.com/)<your-username>/boron.git
cd boron
npm install

```

### Environment Setup

Copy the example environment file (if present) and fill in your local configuration:

```bash
cp .env.example .env.local

```

### Running Locally

```bash
npm run dev

```

## Project Structure (Example)

```text
boron/
├── src/
│   ├── components/
│   ├── features/
│   └── lib/
├── public/
├── docs/
└── README.md

```

## Contributing

Contributions, bug reports, and documentation improvements are welcome.

1. Fork the repository.
2. Create a feature branch (`git checkout -b feat/your-feature`).
3. Commit your changes with a clear message.
4. Open a Pull Request describing the problem and solution.

## License

This project is open source. Add a `LICENSE` file (for example, MIT) and update this section before publishing releases.

```

Sesuaikan `<your-username>`, perintah `npm` (jika memakai `pnpm`/`bun`/framework lain), dan struktur folder di atas agar cocok dengan isi repo Boron yang sebenarnya.

```
