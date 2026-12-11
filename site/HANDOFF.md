# Robert Meza site: preview and Wix handoff

The preview is a static one-page site in this folder (`index.html`), built with the Taste skill's
service-site workflow. Open it through any local web server (for example `npx serve site`), not as a
`file://` page.

## Page map

The brief's six pages are one scrolling page with an anchor per section. On Wix they can stay one
page with anchor links, or become separate pages with the same blocks.

| Brief page | Section id | What it holds | Picture |
|---|---|---|---|
| Home | `#top` (hero) + `#approach` | Name, plain description, Start a conversation, the "Not your typical lobbyist" statement | Portrait or documentary photo, 4:5 |
| Mission / Vision | `#mission` | Two short statements, two documentary photos | Two photos, 3:2 |
| Who We Work With | `#services` | The four candidate services, one line each | One photo, 4:5 |
| (Approach) | `#how` | Three steps of how Robert works, one photo each, revealed while scrolling | Three photos, 3:2 |
| About Us | `#reel` | About heading, sizzle reel (poster, captions, click to play) | Reel poster 16:9 |
| Team | none yet | Hidden until names, roles and photos are approved (a comment in `#reel` marks the spot) | Portraits 4:5 |
| Contact | `#start` + footer | Inquiry form (name, email, organisation, what you are working on) | none |

## Look

- Colours: warm neutral ground `#f3eee4`, surface `#e8e0d1`, navy ink `#16213e`, navy action
  `#1d3a7a`, deep gold `#d4ac55` used only on the navy band and footer (gold on navy is about 7:1).
  Deep purple was left out on purpose: the skill rules out violet tones, and navy carries the brand.
- Type: Source Serif 4 for headings (regular weight, large, tight tracking), Libre Franklin for text.
  Both are on Google Fonts and available in Wix.
- Buttons: square-edged blocks, navy fill; the footer button is gold on navy.
- Motion: the hero fades in once; the approach statement darkens word by word as it scrolls past; the
  three "How Robert works" photos wipe from one to the next. Under reduced motion all three are still
  and the steps sit side by side.

## Copy (draft, for Robert's approval)

- Hero h1: "Robert Meza, campaign and policy strategist"
- Hero line: "Robert works on four things: campaign strategy, policy consulting, coalition building and
  speaking. In each, the job is getting the people an issue depends on into one room."
- Statement: "Not your typical lobbyist. A lobbyist usually speaks for one side. Robert starts by
  finding everyone with a stake in the outcome, works out what they can agree on, and builds the plan
  from there."
- Mission: "Help people who disagree find the part of an issue they can move together, and see it
  through to a decision."
- Vision: "Public decisions made with more of the people they affect at the table, earlier, so fewer
  of them end in a standoff."
- Services: Campaign strategy, Policy consulting, Coalition building, Speaking (one line each, see the
  page).
- How Robert works: Listen to each side / Bring them to one table / Carry one ask forward.
- Contact: "Tell Robert about your issue. Say what you are working on and who else is involved. You
  will get a reply by email."

Not used on the public page until Robert confirms them: "Ameliorate" / "Ameliorate RM" (brand name
options, idea: make things better) and the handwritten line "Work is a work of art".

## Form requirements (Wix Forms)

- Fields: Name (required), Email (required, email type), Organisation or campaign (optional), What you
  are working on (required, multi-line).
- Button: "Start a conversation". Confirmation after a real send: "Your message is in. Robert will
  reply by email."
- Errors under each field, naming what to type. Send to Robert's new business email (to be confirmed).
- The preview form opens a `mailto:` on a `.example` address as a stand-in; it shows no success line.

## Reel requirements

16:9 MP4 (H.264), a poster frame, and an English caption file (`.vtt` or Wix's caption upload). It
plays only when clicked, with controls, never autoplaying with sound.

## Stand-in photographs (replace with Robert's own)

All from Wikimedia Commons under open licences, credited in `credits.html`. None shows Robert,
his clients or his events.

| Where | Stand-in | Replace with |
|---|---|---|
| Hero | A state capitol's upper hall (Wisconsin) | Robert's approved portrait or a documentary photo of him at work |
| Mission | A panelled town hall meeting room; a full conference hall | Two photos of Robert's own meetings or events |
| Services | Voters checking in at a polling place | Campaign or field work Robert led |
| How Robert works | A small working session; four people at one table; a speaker taking questions | One photo per step from Robert's work |
| About (reel poster) | A legislative hearing room from the gallery | A frame from the reel |
| Contact | A community meeting in a circle of chairs | A photo of Robert in conversation |

## Browser check (done on the preview)

Checked in headless Chromium at 1440x900 and 390x844, plus a reduced-motion pass:
- Tab reaches "Skip to content" first; every nav link lands on its section; the phone menu opens and
  closes, and its button reports its state.
- Under reduced motion nothing is hidden and the "How Robert works" steps sit still in one screen.
- The form flags each empty field under the field, focuses the first one, and catches an email
  without an @. It has no real destination yet, so it shows no success message.
- The reel frame shows its poster, has no controls and does not autoplay until the file is added.
- All photos load. The skill's contrast checks found no failures. Its finish gate passed, with two
  waivers: no hard fact in the hero (the brief has none to use yet), and the gold footer button.

## Needed before launch

Content
- Robert's approved bio and career highlights (verified)
- Approved headshots and documentary photos (every photo in the preview is a licensed stand-in from
  Wikimedia Commons, listed in `credits.html`)
- Artwork and its intended role
- Sizzle reel file, poster and captions
- Team or collaborator names, roles and photos (Team section stays hidden until then)
- Final services, audiences, and partisan or nonpartisan positioning
- Any examples, campaign results, press or testimonials, with permission to publish names
- Social links (the footer has none until they are given)
- Decision on Ameliorate / Ameliorate RM, and on "Work is a work of art"
- Sign-off on the draft copy above (the approach statement and the three steps describe a way of
  working, not specific results)

Accounts (Robert should own each)
- Domain `robertmeza.com`: confirm ownership and the GoDaddy account holder
- New business email address (the form's destination)
- Wix plan and site owner
- Privacy policy (needed once the form collects data)
