# Foot & Wheels — Editable Site

Open `index.html` in any browser to preview (double-click it, or drag into a browser tab). No server needed.

## How to swap in your own media

Replace the placeholder files inside `images/` and `videos/` with your own —
**keep the exact same filename** and it'll show up automatically. No code editing required.

If you'd rather use different filenames, open `index.html` in a text editor (VS Code recommended),
search for the old filename (e.g. `street-network.jpg`), and replace it with your new one.

---

## IMAGES  (folder: images/)

| Filename                          | Used for                                              | Recommended size        |
|------------------------------------|--------------------------------------------------------|--------------------------|
| hero-accident-frequency.png       | Hero background **and** the "Accidents" tab in the layer toggle | 1600×900 or larger, landscape |
| street-network.png                | "Network" tab in the layer toggle                     | 1600×900 or larger, landscape |
| street-context.png                | "Context" tab in the layer toggle                     | 1600×900 or larger, landscape |
| pipeline-diagram.png              | Workflow / methodology diagram, Section 03            | 1600×900+, works best on a light/neutral background |
| kmeans-prototypes.png             | K-Means cluster prototypes figure, Section 04          | 1600×900+, works best on a light/neutral background |
| tsne-high-correlation.jpg          | Reference example — high-correlation t-SNE plot, Section 04 | already final, from original deck — no need to replace |
| tsne-low-correlation.jpg           | Reference example — low-correlation t-SNE plot, Section 04  | already final, from original deck — no need to replace |

## VIDEOS  (folder: videos/)

| Filename          | Used for                                        |
|--------------------|--------------------------------------------------|
| og_00.mp4          | Original dataset — t-SNE distribution clip       |
| og_01.mp4          | Original dataset — cluster detail clip           |
| new_00.mp4         | Extended dataset (traffic lights/signage) — t-SNE distribution |
| new_01.mp4         | Extended dataset (traffic lights/signage) — cluster detail |
| tsne_comp.mp4      | Side-by-side comparison — t-SNE, original vs extended |
| kmeans_comp.mp4    | Side-by-side comparison — K-Means, original vs extended |

All current video placeholders are tiny 2-second labeled clips just so you can see where each one lands —
swap in your real renders (any resolution, mp4 format recommended for broadest browser support).

---

## Don't forget

Open `index.html` and search for **"MY ROLE"** — there's a placeholder paragraph there
that needs your real, specific contribution to the project before this goes out to anyone.
It's intentionally left unfinished; see the dashed amber border around it.

## File structure

```
foot_and_wheels_site/
├── index.html          ← the page itself
├── MANIFEST.md          ← this file
├── images/
│   ├── hero-accident-frequency.png
│   ├── street-network.png
│   ├── street-context.png
│   ├── pipeline-diagram.png
│   └── kmeans-prototypes.png
└── videos/
    ├── og_00.mp4
    ├── og_01.mp4
    ├── new_00.mp4
    ├── new_01.mp4
    ├── tsne_comp.mp4
    └── kmeans_comp.mp4
```
