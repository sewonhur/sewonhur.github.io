# Sewon Hur — academic website

A dependency-free static site designed for GitHub Pages and the custom domain `www.sewonhur.com`.

## Preview locally

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish

Push the contents of this directory to the root of a GitHub repository, enable GitHub Pages from the `main` branch, and keep the included `CNAME` file. DNS should only be changed after the GitHub Pages preview has been reviewed.

## Updating the CV

The CV is served from **two** locations — both are linked externally, so replace both with the new PDF, keeping the filenames unchanged:

- `assets/Sewon-Hur-CV.pdf` (linked from the site navigation)
- `personal/CV.pdf` (legacy URL from the previous site)

## Seminars page

`seminars/index.html` lists the seminars Sewon organizes or helps organize, in date order, one `<li class="research-item seminar-item">` per talk (date, speaker, affiliation, series and host). Update it whenever a seminar is scheduled or its details change (date, time, paper title), and move finished terms below the current one. The working record of invitations and confirmations is `Sandbox/faculty/seminar/NOTES.md`; only confirmed details go on the page. The room is never listed (host institution only); visitors ask for it by email.
