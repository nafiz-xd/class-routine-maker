# Class Routine Maker

A simple web app for students to build their weekly class routine — with today's classes highlighted automatically.

## Live Demo

https://nafiz-xd.github.io/class-routine-maker/

## Features

- **Bangladesh university week** — Saturday to Thursday columns, with Friday treated as the weekend (off day)
- **Add, edit & delete classes** — course name, course code, teacher, room, day, start/end time, and a color (auto-picked per course, changeable)
- **Weekly grid view** — one column per day, classes sorted by start time, with an overlap warning if two classes clash
- **Today's classes strip** — the current day is detected from the real date, its column is highlighted, and today's classes are listed in time order with "Happening now" / "Up next" badges; friendly messages on Fridays and class-free days
- **Auto-save** — everything is stored in your browser's localStorage, no account or server needed
- **Sample routine included** — a small CSE routine (C Programming, Discrete Math, English, Physics + labs) loads on first visit so you can see how it works
- **Print-friendly** — one click prints just the routine table in a clean landscape layout

## Tech

- HTML, CSS, JavaScript (single self-contained `index.html`, no build step, no dependencies)
- localStorage for persistence
- Responsive grid layout + print stylesheet

## Author

**Nafiz Bin Azad** — CSE student at Southeast University, Dhaka, Bangladesh.
GitHub: [@nafiz-xd](https://github.com/nafiz-xd)
