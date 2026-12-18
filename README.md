# DIY homepage: UI changes and rationale

**[▶ Open the live prototype](https://webknotpms-blip.github.io/DIY_LandingPage/)**

The files in this repo are the code. To see the page itself, use the link above. Switch between the two button options with the bar at the top of the page.

## The problem we're solving

Students couldn't tell where their saved resumes and past interviews live. The cards were titled "Create a Resume" and "Take an AI Interview", so students took them to be for starting something new only. The line saying past work was also there sat in the description, and most students read only the heading. So a returning student looking for something they'd already done had no clear reason to click either card.

## What changed

| Area | Before | After | Why |
|---|---|---|---|
| Card headings | Create a Resume / Take an AI Interview | Create or view resumes / Take or review AI interviews | Each heading names both actions the next page offers, new and past work, because students read headings and skip descriptions. Kept short so each fits on one line on a phone |
| Page header | Breadcrumb, page title and a second "DO IT YOURSELF" block | Breadcrumb plus one hero with a short description and an illustration | Removes the repeated title and gives the page a clear starting point |
| Hero text | "Practice by doing. Take tests to find out where you stand" | "Work on your resume and interview skills, your way. Each step shows you what employers look for." | Written in the GLR voice: a professional career guide that treats students as capable and gives direction |
| Capitalisation | Title Case ("Take an AI Interview") | Sentence case ("Take an AI interview") | Easier to read at a glance, and consistent across the app |
| Alignment | Centred text | Left-aligned | Easier to scan, because every line starts in the same place |
| Line breaks | Single words left alone on the last line | No word left on its own line | Cleaner, easier to read |
| Colour | Two card colours | One light green for both cards, from our existing palette | Stays within the design system |
| Click area | Small arrow icon only | The whole card is clickable, with a visible button as the cue | A bigger target is easier to hit, especially on phones |
| Sizing | Large title, cards sized like a hero | Page title 24px, card titles 18px, body 14px; card padding 20px (16px on phone); 16px gaps; all spacing on an 8px grid | Sized to each element's role so the page reads as one tidy block and fits above the fold on a laptop |
| Button size | Small arrow | 40px on desktop, 44px on phone | Large enough to tap on a phone without making desktop cards heavy |

## What we deliberately didn't do

We considered showing each student's latest resume on the card ("Continue where you left off"). We dropped it because it needs new API calls and adds build effort and cost for a small gain. The card is static and looks the same for every student.

## Button options: choose one

| | Secondary | Icon only |
|---|---|---|
| Look | White button with a grey border and a label ("Go to resumes"). On hover the text and border turn green; when pressed it fills green. | Round arrow button in the corner. On hover it turns green; when pressed it fills green. |
| Pros | The label tells students exactly where they're going. Matches the buttons already used in the app. Clear for first-time users and screen readers. | Cleaner and quieter, so the headings stand out more. Takes less space. |
| Cons | Adds a little more text to each card. | An arrow alone doesn't say where it leads, so it relies on the heading. Less obvious to first-time users that the card is clickable. |
| Best when | Clarity matters more than minimalism, as for new students | Students already know the page |

**Recommendation:** Secondary. The problem we set out to fix is students not knowing what a card leads to, and a labelled button reinforces the heading. Icon only would bring some of that ambiguity back.

## Still open

- **Green:** the live app's button green is lighter than the green in the prototype. We need to agree one value and check it has enough contrast with white text.
- **Phone navigation:** the phone version hides the sidebar for now. The navigation will be designed separately.
- **How it works:** the page doesn't yet explain how the tools work or link to the guided walkthrough video. We'll address this next.
