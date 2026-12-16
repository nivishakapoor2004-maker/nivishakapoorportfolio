# Site guide — what each element is and how to change it

## Folder
- `index.html` — all the content (text, sections, pop-ups).
- `styles/style.css`, `style-2.css` — original look. `styles/refine.css` — the clean-up layer (loaded last; edit colours/edges here).
- `scripts/` — behaviour. `enhance.js` runs the vinyl player; the others open pop-ups, highlight the menu and send the contact email.
- `assets/images/` — every picture. `assets/documents/` — your resume PDF.

## Page elements
| Element | What it is | Where |
|---|---|---|
| Header / menu | Logo "Nivi*" + 7 links. The taped label follows where you are on the page. | top |
| Hero | Name, three-line intro, two buttons, taped photo. | `#home` |
| Polaroid | White-framed photo with a strip of tape. Straightens and grows when touched. | hero, About, Snapshots, contact |
| Torn-paper block | Text on a paper scrap with a slightly ragged edge. | About, contact |
| Work card | One internship: dates, role, summary, "Explore experience" button. | `#work` |
| Project card | One academic project with a cover image and "View case study". | `#projects` |
| Pop-up (dialog) | The full write-up that opens over the page. Close with ×, Esc or by clicking outside. | `w0`–`w2` (work), `p0`–`p3` (projects), `research`, `poem-*` |
| Work by account | Tap-to-open list of what you did for each Ogilvy brand. | inside Ogilvy pop-up |
| Roles & responsibilities | Tag labels for Kati Patang (not clickable). | inside Kati Patang pop-up |
| Toggle (+ / –) | Collapsed section. Tap to open or close. | slides, writing samples, quotes, research tables |
| Poem / sketch note | Sticky note that opens the poem or sketch. | `#creative-corner` |
| Bookshelf | Book spines. | `#beyond` |
| Vinyl | Song button. Tap to play, tap again to pause. | Soundtrack of my life |
| Contact form | Opens the visitor's email app with the message filled in. | `#contact` |

## Turn on in-page music
In `index.html` find `<button class="song" data-yt="" …>` and paste the YouTube video id into `data-yt`.
Example: `https://www.youtube.com/watch?v=ABC123xyz` → `data-yt="ABC123xyz"`.
Until an id is filled in, that vinyl opens the song on YouTube instead. The player needs the site to be hosted online (it will not play when you open the file from your computer).

## Add a photo to a work pop-up
Copy a picture into `assets/images/`, then inside the pop-up add:
`<figure class="polaroid dialogphoto"><img alt="Describe the photo" src="assets/images/your-photo.jpg"/></figure>`
