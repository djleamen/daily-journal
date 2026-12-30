# Daily Journal

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Java](https://img.shields.io/badge/Java-8%2B-red?logo=java)
![UI Toolkit](https://img.shields.io/badge/Java%20Swing-UI-lightgrey)
![Storage](https://img.shields.io/badge/Storage-JSON-blue)
![Security](https://img.shields.io/badge/Security-Password%20Protected-critical)
![Last Commit](https://img.shields.io/github/last-commit/djleamen/daily-journal)

Daily Journal is a Java Swing application that allows users to create and manage daily journal entries. The application provides a user-friendly interface for writing, editing, and deleting journal entries. Users can also view their entries in a list format, making it easy to navigate through past entries.

![The main window with sample entries: a year overview grid above the list of recent entries](docs/screenshot.png)

## Features

Journal Entry Management:
- Create, edit, and delete daily journal entries.
- Each entry includes a title, editable date, location, tags, and content.

Persistent Storage:
- Entries are saved to and loaded from a JSON file (e.g. journal_entries.json).

Year Overview Graph:
- A visual grid (similar to GitHub’s commit graph) that displays daily entry activity throughout the year.

Recent Entries List:
- Displays the most recent entries (with date and title) for quick access.

Tag System and Global Tag Management:
- Add multiple tags per entry.
- Global tags are stored in a separate JSON file (tags.json).
- Manage global tags (including deletion, which removes the tag from all entries).

Unified Filtering:
- A single “Filter” button lets you filter entries by either tag or location using a popup dialog.

Password Protection:
- A password lock prompts the user on startup.
- The password is stored as a salted PBKDF2 hash in `password.json`, with an option to set a new password if needed.
- The password locks the app, not the data. Entries are saved as plain text in `journal_entries.json`, so anyone who can open that file can read them.

## To run:

Use `./run.sh`.

Alternatively, run:

1. `javac -d bin src/java/main/*.java`

2. `java -cp bin JournalApp`

If using an IDE such as VSCode, you can also run `JournalApp.java` directly.

You need a JDK, version 8 or newer. The app saves its files in the folder you run it from.

## Tests

With JDK 11 or newer and Maven installed, run `mvn test`.
