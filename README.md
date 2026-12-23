# Drive Organizer

> A lightweight file-management tool that helps users scan, understand, and organize files across selected drives and folders.

Drive Organizer reduces the effort of manually sorting files. Choose a location and the file types to scan, review what was found, then confirm before files are moved into category-based folders.

## At a glance

- **Find files:** Scan a selected drive or folder for chosen extensions.
- **Understand storage:** Review file counts, sizes, categories, and largest files.
- **Organize safely:** Move files into category folders only after confirmation.
- **Stay in control:** Review scan results before making changes.

## How it works

```mermaid
flowchart TD
    A([Open Drive Organizer]) --> B[Choose a drive or folder]
    B --> C[Select file extensions]
    C --> D[Start scan]
    D --> E[Scanner finds matching files]
    E --> F[Analyzer calculates counts, sizes and categories]
    F --> G[Show scan summary and largest files]
    G --> H{User confirms organization?}
    H -- No --> I([Stop; files remain unchanged])
    H -- Yes --> J[Organizer checks destination and file safety]
    J --> K[Create or use category folders]
    K --> L[Move eligible files]
    L --> M[Report moved, skipped and failed files]
    M --> N([Complete])
```

## Project evolution

The project has evolved in stages, from a command-line utility to a browser-based local file organizer.

```mermaid
flowchart LR
    V1["Version 1<br/><b>CLI File Organizer</b><br/>Scan → Classify → Move"]
    V2["Version 2<br/><b>Google Drive Integration Exploration</b><br/>Cloud API and upload workflow"]
    V3["Version 3<br/><b>Browser-based Organizer</b><br/>Choose location and extensions<br/>Review → Confirm → Organize"]
    V1 --> V2 --> V3
```

| Version | Focus | Value |
|---|---|---|
| **V1 — Core utility** | Command-line scanning, classification, analysis and file movement. | Established the core file-organization logic. |
| **V2 — Cloud integration exploration** | Explored Google Drive API connectivity and upload workflows. | Investigated extending file management beyond the local workflow. |
| **V3 — Browser interface** | FastAPI backend connected to a browser UI for drive/folder browsing, extension selection, scan review and confirmed organization. | Makes the workflow easier to use while retaining control over file movement. |

## Main components

```mermaid
flowchart TB
    UI["Browser Frontend"]
    API["FastAPI API"]
    SCAN["Scanner"]
    ANALYZE["Analyzer"]
    ORGANIZE["Organizer"]
    CONFIG["Configuration"]

    UI <-->|HTTP / JSON| API
    API --> SCAN
    API --> ANALYZE
    API --> ORGANIZE
    SCAN --> CONFIG
    ORGANIZE --> CONFIG
```

- **Frontend:** Provides the drive/folder picker, extension selection, scan report and confirmation experience.
- **FastAPI backend:** Connects the browser interface to the Python functions through API endpoints.
- **Scanner:** Finds files matching the selected extensions.
- **Analyzer:** Summarizes file counts, sizes and categories, and identifies large files.
- **Organizer:** Handles confirmed file moves and reports outcomes.
- **Configuration:** Defines supported extensions, categories, excluded directories and destination settings.

## Benefits

- **Less manual work:** Reduces repetitive file sorting.
- **Better visibility:** Shows what is taking up space before files are moved.
- **More deliberate organization:** Users review the results and confirm before changes happen.
- **Reusable workflow:** Select different locations and file types for different cleanup tasks.
- **Clear feedback:** Reports successful moves, skipped files and failures.

## Run locally

From the project root, activate your virtual environment and install the project dependencies:

```powershell
python -m pip install -r requirements.txt
```

Start the API:

```powershell
python -m uvicorn api:app --reload --host 127.0.0.1 --port 8000
```

In a second terminal, serve the frontend (if it is in the current project directory):

```powershell
python -m http.server 5500
```

Open the frontend at `http://127.0.0.1:5500` and the API documentation at `http://127.0.0.1:8000/docs`.

## Safety notes

- Review the scan report before organizing files.
- File movement should require explicit confirmation.
- Test with temporary folders before using the tool on important files.
- Keep the API bound to `127.0.0.1` during local development. Do not expose filesystem operations publicly without appropriate authentication and access controls.

## Project status

Drive Organizer is being developed iteratively. The local scanning, analysis and organization workflow is the core; browser/API integration should be tested end-to-end in the target environment before describing the application as production-ready.

---

**Drive Organizer — scan it, understand it, organize it.**
