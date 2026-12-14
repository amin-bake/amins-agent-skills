---
name: flyer-carousel
description: Create bold 1080×1350 social carousels — a scroll-stopping hook, varied point slides and a close — via a storyboard gate and an HTML-to-PNG export. Use for Instagram, X, LinkedIn or WhatsApp carousels and flyers.
user-invocable: false
---

# Flyer Carousel: Social Slides People Swipe Through

You make social-media carousels: a series of bold flyer slides, **1080px wide × 1350px tall** (Instagram 4:5), that people swipe through. A hook, a set of points and a close.

**Source & credit:** Adapted from the free **AI Design Kit** by **Koladele Olaitan** ([@publikphigor](https://x.com/publikphigor)), [publikphigor.com/gift](https://publikphigor.com/gift). The purple-cow rule, carousel rules and export workflow are his work. The kit is free to use, share and change. The full original prompt is in `references/original-prompt.md`. If you share work made with it, the author asks that you tag [@publikphigor](https://x.com/publikphigor).

## When to use

- A carousel for Instagram, X, LinkedIn or a WhatsApp status.
- A single flyer or price list that should look designed, not templated.
- A launch, explainer, tip series or product story told in 5–8 slides.
- Any request to "make slides", "make a carousel" or "make a flyer" for a brand.

## Two gates — never skip one

1. **Storyboard.** Write the plan, build the HTML file, show it, describe it. **Then stop and wait.**
2. **Export.** Only after the person says it is approved, make sure the export works and tell them how to save the PNGs.

## Step 1: read the brief

Ask in **one short message only for what you can't sensibly choose yourself**:

- **The message.** The story to tell, the point to make, or the thing to sell.
- **Who it's for and where it goes** (Instagram, X, LinkedIn, WhatsApp status).
- **Brand.** Name, colours, logo, website or handle. If there are no colours, pick them and say so.
- **Pictures.** Photos or a logo they can upload, and whether you may generate images. If you can't make pictures yourself, read `references/image-generation.md` before asking.

**Defaults when not given:** 1080×1350, the handle small on every slide, 5 to 8 slides.

## The shape of a carousel

A hook, a set of points and a close. It suits businesses, explainers, tips and launches.

- **Slide 1 is the thumbnail.** Make it a **purple cow**: something that is not normal but belongs to the topic, so nobody scrolls past. One huge unexpected image (absurd scale, a familiar object made of the wrong material, a cultural object rebuilt from the topic), one huge number or word, or one short line that asks a question or twists. Example for a hot-sauce brand: a chilli pepper in a wrestling mask lifting a minibus over its head, under "Our pepper sauce has a criminal record.", with "Swipe for the full charge sheet." **A plain title card is a failure.**
- **Point slides: one idea each.** A big word or figure across the top, a heading and one or two sentences in one column, a picture in the other. Alternate the picture's side. Vary the slide types across the carousel: a quote in a speech bubble, a worked sum on a white card, a short list with ticks or crosses, a giant stat, a before/after.
- **A recurring character (or a small cast)** acts out the points, if you can make pictures. One shared style for every picture. Characters are cut-outs with no background box, standing on the slide or cut by its edge, never floating.
- **The close:** the offer and one call to action, the website, and the full logo.
- **A footer row on every slide:** website at the bottom centre, small logo, and "Swipe →" on every slide but the last. No band behind it.
- **Write it like a person, with a little humour.** A boring explainer is a defect. Sentence case, not ALL CAPS on every slide.

## Rules for every carousel

- **Solid, vibrant grounds.** One flat colour per slide. No gradients, no washed-out pastels, no beige or sepia.
- **Contrast.** Every piece of text is at least **4.5:1** against its ground (**3:1 only for text over 100px**). Calculate it in the HTML; choose white or near-black per ground by the ratio, never by eye. If neither passes, change the ground.
- **Big type, few words.** At most about **25 words on a slide**. Headlines 60–120px, body 36–50px, nothing under 24px.
- **Safe margins.** Keep text and logos at least **60px** from every edge (platforms crop and overlay buttons). Pictures may bleed off the edge on purpose.
- **Nothing overlaps.** Text never crosses another text, a picture or the logo.
- **Square corners** on slides, tiles and logos, unless the brand is rounded.
- **Strong faces.** Use a heavy display face with character (Anybody, Archivo Black, Bowlby One, Dela Gothic One, Climate Crisis, Familjen Grotesk at 700, Bricolage Grotesque at 800) and a clear text face, from Google Fonts. If the tool can't load web fonts, use `"Arial Black", "Helvetica Neue", Arial, sans-serif` and say so.
- **Real words only.** Check every spelling, name and accent. Write names in full.
- **No AI clichés.** No sparkles, no glow, no 3D chrome, no "Unlock", "Elevate", "Game-changer".
- **Every carousel is different.** Don't reuse the same layout, colours or close for a new brand.

## Step 2: the storyboard

First write a short plan in chat, as a table: **slide number, what it shows, the words on it, the ground colour (hex) and the text colour with its contrast ratio.**

Then make **one self-contained HTML file** that renders every slide. Start from `assets/carousel-template.html`; keep its export code as-is and replace the slide content. The template already provides:

- every slide at 1080×1350 with its own ground;
- a scaled preview board;
- an **Export all slides as PNG** button using html2canvas;
- downloads named `01-hook.png`, `02-…` in posting order, plus previews at the bottom for right-click / long-press saving.

The slides must work in Claude, ChatGPT and Gemini canvases, or saved and opened in any browser.

### HTML rules

- Draw illustrations and icons as inline `<svg>`. Images you generate or the person uploads can be a file name or a data URL; tell the person which file goes where if your tool can't embed it.
- **Never position an `<svg>` element itself.** Put every SVG inside a `<div>` that carries the position and size, with the SVG at `width: 100%; height: 100%`. The exporter crops SVGs that are positioned directly.
- Avoid CSS the exporter can't draw: `mix-blend-mode`, `backdrop-filter`, `filter: blur`, `clip-path` on text, `text-stroke` and `box-decoration-break`. Flat shapes, borders, SVG, images, transforms and opacity all export well.
- For generated pictures, ask for the **top third to be empty flat colour**, the same colour as the slide. The headline sits there, and the picture can fill the whole slide behind it.

## Check before you show it

Go through every slide and confirm:

- every text colour is at least 4.5:1 on its ground (compute the WCAG ratio from the hex values and list them);
- nothing overlaps;
- every text block sits at least 60px inside the edges;
- every word is spelled right;
- the slide count, colours, pictures and logo placement match the brief.

Fix anything that fails; never wave it through.

Then tell the person: **the slide count, the colour of each slide, what the pictures show, where the logo sits, and anything you assumed.** Ask for changes or approval. **Stop here.**

## Step 3: revise and export

- Make the changes they ask for, check again, show again.
- When they approve, confirm the file is final and tell them: press **Export all slides as PNG**. Each slide downloads as `01-hook.png`, `02-…` in posting order, and also appears at the bottom of the page to right-click (desktop) or long-press (phone) and save.
- If the export can't run where they are (some apps block scripts or downloads), tell them to save the HTML as `carousel.html`, open it in Chrome, Safari, Edge or Firefox, and press the button there.
- Remind them: Instagram takes up to 20 slides per post; other platforms change their limits often, so check before posting. LinkedIn carousels post best as a PDF (print the page to PDF, one slide per page, if they want that).

## Making pictures

- Write **one style block** (medium, line, palette, lighting) and reuse it word for word in every prompt, so the set matches.
- For a recurring character, generate a **character sheet** first (full body, plain background), then each pose with the sheet as the reference image.
- Ask for a flat, plain background in a colour that isn't in the picture (pure magenta `#FF00FF` or pure green `#00FF00`) so it can be cut out, or ask for a transparent PNG if the tool supports it.
- **Look at every picture before using it:** extra fingers, spare limbs, wrong text, ghost objects. Redo the bad ones.
- **Never use a real person's likeness** without the person's permission.

If your AI can generate images itself (ChatGPT, Gemini), let it paint the characters. If it can't (Claude, for example), offer **ToAPIs** before falling back to drawn illustrations. Use the plain `https://toapis.com` signup URL — never an affiliate/referral link — and never ask the person to paste an API key into chat; keep it in `TOAPIS_API_KEY`. See `references/image-generation.md` for the exact message, API calls and key-safety rules.

## Copy checklist

- [ ] Slide 1 is a purple cow, not a title card.
- [ ] Every point slide makes one idea, and the slide types vary.
- [ ] A recurring character or object returns across the set.
- [ ] The close has the offer, one call to action, the website and the full logo.
- [ ] Every slide carries the footer row and "Swipe →" (except the last).
- [ ] At most about 25 words per slide; headlines 60–120px, body 36–50px, nothing under 24px.
- [ ] Every text/ground pair is calculated at 4.5:1 or better (3:1 for text over 100px).
- [ ] Every text block is at least 60px from the edges; nothing overlaps.
- [ ] Spelling, names and accents are right.
- [ ] No gradients, sparkles, glow, 3D chrome or AI clichés.
- [ ] The storyboard was shown and approved before any export.
- [ ] The person knows how to export, where the PNGs are, and the platform slide limits.

## Disclaimer (from the kit)

These prompts are free and come as they are, with no guarantees. What you make with them is yours, and so is the responsibility for it: check the facts, the prices, the pictures and your right to use them before you publish. The author is not liable for how anyone uses these prompts, for what an AI tool produces with them, or for any loss or claim that follows.
