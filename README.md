# Web Development Practice

An archive of front-end exercises, notes, practice websites and earlier project snapshots. The repository is organized by topic rather than as a single application.

## Explore the exercises

| Area | Starting point |
| --- | --- |
| HTML | [HTML lessons](Front-end%20development/html/) |
| CSS | [CSS lessons](Front-end%20development/css/), including [the display exercise](Front-end%20development/css/video%2011/index.html) |
| JavaScript | [JavaScript lessons](Front-end%20development/js/) |
| Independent exercises | [Exercise websites](My%20Work/exercise%20websites/) and [practice websites](My%20Work/practice%20websites/) |
| Revision notes | [HTML, CSS and JS notes](notes/) |
| Historical project snapshots | [Projects](projects/) |

## Run a standalone exercise

Choose a folder containing an `index.html`. From the repository root:

```bash
cd "Front-end development/css/video 11"
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in a browser. Windows users can use `py -m http.server 8000 --bind 127.0.0.1` instead. Stop the server with Ctrl+C. For a simple non-networked HTML exercise, opening its HTML file directly also works.

Keep paths and assets alongside the exercise. A server rooted at that exercise folder avoids unintentionally exposing unrelated files. Project snapshots may have their own setup steps; the [NEXORA snapshot README](projects/NEXORA-V1.0/README.md) explains the server-based project. Maintained project repositories are [NEXORA](https://github.com/karthikeya9reddy/NEXORA) and [Spootitify](https://github.com/karthikeya9reddy/spootitify).

## Practice checklist

- Inspect the page at narrow and wide viewports.
- Use keyboard navigation and check readable labels and focus.
- Check the browser console for missing assets and errors.
- Test a changed input or layout assumption before moving on.

These are learning exercises, not a single deployed application. Use only media and assets you have permission to use.
