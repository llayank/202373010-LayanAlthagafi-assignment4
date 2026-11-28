# assignment4 – Layan Althagafi Portfolio

A responsive personal portfolio web application for Layan Althagafi, a Software Engineering student at KFUPM.
It presents my background and projects, shows my latest public GitHub repositories live from the GitHub API,
and includes a validated contact form. Assignment 4 is the final version: it builds on Assignments 1–3 and
polishes the site into a finished, deployed product.

**Live site:**  https://llayank.github.io/202373010-LayanAlthagafi-assignment4/

## Features

### About and personalisation
- A greeting that changes with the time of day (Good Morning / Afternoon / Evening).
- Visitors can save their name, and the greeting uses it on later visits. **Not you? Change name** clears it.
- A visit timer shows how long the visitor has been on the page.
- A light / dark theme toggle that follows the system setting by default and remembers the visitor's choice.

### Projects
- Filter by technology (All, HTML/CSS, JavaScript, Full-Stack), then by level (Beginner / Advanced), then sort
  (newest, oldest, or A–Z). The three controls work together.
- A different message appears for each level, and a results count shows how many projects match.
- If nothing matches, an empty-state message with a **Reset filters** button appears.
- The last choices are remembered between visits.

### Live GitHub repositories (API integration)
- Loads my most recently updated public repositories from the
  [GitHub REST API](https://docs.github.com/en/rest/repos/repos#list-repositories-for-a-user), skipping forks.
- Each card shows the name, description, main language, stars, and last update.
- **New in Assignment 4 – language breakdown:** a bar and legend showing which languages my repositories use,
  calculated from the same API response (no extra request).
- Loading indicator, clear error messages (offline, timeout, rate limit, profile not found) and a **Try again** button.
- **New in Assignment 4:** if the visitor was offline, the section retries automatically when the connection returns.
- Results are cached for 10 minutes so refreshes don't use up GitHub's hourly request limit.

### Contact form
- Checks name length, email format, and message length, with an error under each invalid field.
- Live character counter (500 max).

### Polish added in Assignment 4
- The navigation underlines the link for the section currently on screen.
- SVG sun / moon icons for the theme toggle, a favicon, and meta tags for sharing.
- Footer with a GitHub link and **Back to top**.
- Extra small-screen rules (below 380px) so the name form and navigation fit narrow phones.
- Code clean-up (indentation, comments) and updated project text.

## How to Use the Site

| I want to… | Do this |
| --- | --- |
| Switch between light and dark mode | Click the sun / moon button at the top right. Your choice is remembered. |
| Be greeted by name | Type your name under **What should I call you?** and press **Save**. |
| Find a project | Use the technology buttons, the **Level** menu, and **Sort by**. Press **Reset filters** if nothing matches. |
| See my latest code | Scroll to **Latest on GitHub**. If it fails to load, press **Try again**. |
| Send a message | Fill in the contact form. Errors appear under each field until it is valid. |

## Folder Structure

```
assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       └── favicon.svg
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

## Setup Instructions

### open the file directly
1. Clone the repository:

   ```bash
   git clone https://github.com/llayank/202373010-LayanAlthagafi-assignment4.git
   ```

2. Open the `202373010-LayanAlthagafi-assignment4` folder.
3. Double-click `index.html` to open it in a web browser.

No installation, build step, or libraries are needed. An internet connection is needed only for the GitHub section;
the rest of the site works offline.

## Browser Support

Built with standard features supported by current versions of Chrome, Edge, Firefox, and Safari on desktop and mobile.

## Documentation

- [Technical documentation](docs/technical-documentation.md): architecture, API flow, logic, state, performance.
- [AI usage report](docs/ai-usage-report.md): full log of AI use.
- [Presentation slides](presentation/slides.pdf)

## AI Usage Summary

For Assignment 4, Claude helped me compare my Assignment 3 project with the new requirements and add improvements, including a language breakdown bar for my GitHub repositories, automatic retry when the internet connection returns, and an active navigation indicator. It also helped refine the responsive design, update the README and the presentation slides.

Claude also helped me clean up the code, remove unnecessary whitespace, and understand some of the code.

I reviewed and tested the AI output before using it. Full details are in
[`docs/ai-usage-report.md`](docs/ai-usage-report.md).