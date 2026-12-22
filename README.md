# YouTube Homepage UI Clone

A responsive recreation of the YouTube homepage layout built with plain HTML and CSS, no frameworks or JavaScript, made to practise CSS Grid, Flexbox and responsive design.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

> Personal learning project. Not affiliated with YouTube or Google.

## Features

- **Fixed header** with menu icon, logo, search bar, search and voice-search buttons, upload/apps/notifications icons (with a notification count badge) and a profile picture
- **Hover tooltips** on the search, voice-search and create buttons, with a fade-in transition
- **Fixed sidebar** with Home, Explore, Subscriptions, Originals, YouTube Music and Library links and hover highlighting
- **Video grid** of 14 video previews, each with thumbnail, duration badge, channel avatar, title, channel name and view stats; thumbnails link to the real videos
- **Responsive grid** built with CSS Grid media queries:

| Screen width | Columns |
| --- | --- |
| under 350px | 1 |
| 350–750px | 2 |
| 751–999px | 3 |
| 1000px and up | 4 |

## Tech stack

- HTML5
- CSS3 (Flexbox, CSS Grid, media queries, transitions)
- Google Fonts (Roboto)

## Project structure

```
YouTube.com-Clone/
├── index.html          # Page markup
├── styles/
│   ├── general.css     # Base styles and font
│   ├── header.css      # Fixed header, search bar, tooltips
│   ├── sidebar.css     # Fixed sidebar navigation
│   └── video.css       # Video grid and responsive breakpoints
├── icons/              # SVG icons
├── thumbnails/         # Video thumbnails (.webp)
└── channel-pictures/   # Channel avatars
```

## Getting started

No build step or dependencies are needed.

```bash
git clone https://github.com/Ritikpcl/YouTube.com-Clone.git
cd YouTube.com-Clone
```

Then open `index.html` in your browser, or serve the folder with any static server, for example the VS Code **Live Server** extension.

## What I learned

- Laying out a complex page with CSS Grid and Flexbox together
- Building responsive breakpoints with media queries
- Using `position: fixed`/`absolute` for headers, sidebars, badges and tooltips

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
