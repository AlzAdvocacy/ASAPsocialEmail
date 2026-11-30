# ASAPsocialEmail

Build Your Own Social Share Email: a single-page builder field staff use to assemble an advocate email asking folks to share a post about the ASAP Act with the social tool (see the ASAPsocials repo). It is the sibling of the call-ask builder in the EmailBuilder repo and works the same way: pick a subject line, header, greeting, body, 2 buttons, sign-off, and P.S., then copy the pieces into Quorum.

Everything lives in `index.html`. There is no build step. Open the file in a browser or host it on any static web host.

## Before You Share It With Staff

1. **Add the social tool link.** Near the top of the main script in `index.html`, set `SOCIAL_URL` to the live link. Both buttons in every email point there. While it is empty, the builder shows an `[Add social tool link]` placeholder and tells staff to use the link Home Office Advocacy shares.
2. **Get the copy approved.** The subject lines, bodies, buttons, and P.S. lines are a draft library. The bill facts and numbers are carried over from the approved call-ask copy and need a fresh check before sending.

## Where the Content Lives

All in the main script of `index.html`:

| Array | What it holds |
|---|---|
| `SUBJECTS` | Subject lines, each tagged with its pattern |
| `HEADERS` | Header images, drawn on a canvas at 1200 by 480, with alt text |
| `GREETINGS` | Greetings |
| `BODIES` | Email bodies. `top` sits above the first button, `mid` and `close` below it. An optional `note` shows on the option card for staff and never appears in the email |
| `BUTTONS` | Button text for the top and bottom buttons |
| `SIGNOFFS` | Sign-offs |
| `PS` | P.S. lines |

Placeholders: `{FIRST}` shows as `[First Name]` and becomes the Quorum first name placeholder. `[Your Name]`, `[Your Title]`, and `[State]` fill in from the Make It Yours boxes at the top of the page, and stay as highlighted brackets if the boxes are empty. Any bracket that starts with `Add`, like `[Add one sentence about why the ASAP Act matters to you.]`, is highlighted for staff to replace with their own words.
