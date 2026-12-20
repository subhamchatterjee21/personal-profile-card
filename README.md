# Personal Profile Card – Subam Chatterjee

## Project Overview

A single-page professional profile card for Subam Chatterjee, AI Engineer and Software Developer. The design pairs a clean, premium-style card with subtle blue and indigo accents, responsive spacing, and a focused presentation of skills and contact links.

## Features

- Responsive personal profile card with a circular profile photograph.
- Light and dark themes, persisted in browser `localStorage`; follows the system theme when no preference is saved.
- Interactive Python, Generative AI, and AWS badges with tooltips.
- Copy email action with success and error notifications.
- Get in Touch email action.
- GitHub and LinkedIn links, opened in a new tab with `noopener noreferrer`.
- Open to opportunities availability indicator.
- Keyboard focus indicators, keyboard-operable skill tooltips, and reduced-motion support.

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage` and Clipboard API, with a clipboard fallback

## Project Structure

```text
.
├── index.html
├── README.md
└── assets/
    └── Profile_photo.jpg
```

The page styles and scripts are contained in `index.html`. The `.git/` folder contains repository metadata and is not part of the webpage.

## How to Run Locally

Open `index.html` directly in a current browser such as Chrome or Edge. The profile image is loaded from the relative path `assets/Profile_photo.jpg`.

## Testing

The following manual tests have been performed and verified:

- Tested the page in Google Chrome and Microsoft Edge.
- Verified light and dark theme switching and persistence after reload.
- Verified Copy Email and Get in Touch mailto functionality.
- Verified GitHub and LinkedIn navigation.
- Verified keyboard navigation and skill tooltip interactions after the accessibility fix.
- Tested responsive layouts across desktop, tablet, and mobile viewport sizes using Chrome DevTools.
- Inspected the browser console; no errors were reported.

## Contact

- Email: [chatterjeesubham715@gmail.com](mailto:chatterjeesubham715@gmail.com)
- GitHub: [subhamchatterjee21](https://github.com/subhamchatterjee21)
- LinkedIn: [Subam Chatterjee](https://www.linkedin.com/in/subam-chatterjee-958672236/)

## Future Improvements

- Add selected portfolio projects with concise descriptions and links.
- Expand the profile with experience, education, or certifications.
- Add a downloadable résumé link and optional project-specific contact details.
