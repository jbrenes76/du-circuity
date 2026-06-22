# Circuity

**Circuity** is a small browser-based circuit tool originally created for use with **Dual Universe**.

The project is preserved here as a lightweight code archive. The original Dual Universe experience was built around a persistent, single-shard universe. Novaquark later released **myDU**, which allows players to host private servers or connect to community-run servers.

## Repository contents

This repository contains a simple static web application:

- `index.html` — application structure and user interface
- `style.css` — visual styling
- `script.js` — application logic

No compilation or build process is required.

## Running locally

The project may work by opening `index.html` directly in a web browser.

For better compatibility, run it through a small local web server.

### Python

From the repository folder:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### PowerShell

On Windows, from the repository folder:

```powershell
python -m http.server 8000
```

Stop the server with `Ctrl+C`.

## Background

Circuity was created as a utility related to circuit creation in Dual Universe. It is being placed on GitHub primarily for preservation, version history, and long-term storage.

The code dates from approximately February 2022 and is retained as an historical snapshot of the tool in its original form.

## Project status

**Archived / preservation mode**

The project is not currently presented as actively maintained. It may still be useful as:

- a reference for Dual Universe or myDU players
- a starting point for a revised circuit-design utility
- an example of a small static JavaScript application
- an archive of community-created game tooling

## Compatibility

Because the project was created for an earlier version of Dual Universe, some terminology, behaviors, or circuit mechanics may differ from current myDU servers.

## Contributing

This repository is primarily an archive. Forks and adaptations may be created independently.

## License

No license has been declared yet. Until a license is added, the source code remains under its original copyright and should not be assumed to be open for redistribution or modification beyond what copyright law permits.

## Preservation note

The original files were recovered from a Google Cloud Storage bucket and committed to GitHub so the code would no longer depend on a single cloud-storage location.
