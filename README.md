# TasksToDo

**A map-based task manager for field work.** Drop a pin where the work is, attach tasks, notes and links, and see at a glance what is finished.

### [▶ Open the app](https://tasks.feathermq.com/)

![Map with a pin's tasks, notes and links open](docs/images/map.jpg)

| Task overview | Dark theme | Phone |
| --- | --- | --- |
| ![Task overview](docs/images/tasks.jpg) | ![Dark theme](docs/images/dark.jpg) | <img src="docs/images/mobile.jpg" alt="Phone layout" width="220"> |

*Screenshots use sample data.*

## Purpose

Technicians who maintain cameras, cabinets or switches across many sites need to know what to do **and where**. TasksToDo puts the to-do list on the map, with no account to create.

## Features

- **Pins** with a custom symbol of up to 12 characters, plus notes and links
- **Status colours**: red for not started, amber for in progress, green for done
- **Task overview** across all pins, with filters and sorting
- **Search** by pin, task or coordinates, including degrees-minutes-seconds
- **Current location** on the map
- **Save and open** projects as files, for backup or sharing
- **Light, dark and system themes**, and a home-screen install on phones

## How it works

```mermaid
flowchart LR
    U[User] --> A[App state]
    A --> M[Leaflet map]
    A --> T[Task panel and search]
    A <-->|auto-save| L[(Browser storage)]
    A <-->|save and open| F[Project file]
    O[OpenStreetMap tiles] --> M
```

There is no backend. Projects stay in the browser unless you export them. Imported files are validated, and unsafe link types are rejected.

## Run locally

There is no build step.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Project structure

```text
index.html             Layout and dialogs
script.js              State, map, tasks, search, import and export
style.css              Responsive layout and themes
manifest.webmanifest   Home-screen install settings
assets/leaflet/        Bundled map library
```

## Built with

JavaScript, HTML, CSS, [Leaflet](https://leafletjs.com/), [OpenStreetMap](https://www.openstreetmap.org/copyright)

## Limits

- Map tiles need an internet connection.
- Data does not sync between devices; use Save and Open to move it.
