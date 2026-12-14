# Image generation for carousels

Use this when the carousel needs pictures and the AI tool cannot generate them itself. The author's original instructions are in `original-prompt.md`; this file is the operational checklist.

**Source & credit:** The ToAPIs workflow comes from the free **AI Design Kit** by **Koladele Olaitan** ([@publikphigor](https://x.com/publikphigor)). This skill uses the plain ToAPIs URL, not the author's referral/affiliate link, so the agent never steers you through an undisclosed promotion. You can support the author directly via the kit.

## First: decide whether you need it

- **ChatGPT / Gemini** can generate images. Use that and skip ToAPIs.
- **Claude and most chat-only tools** cannot. Offer ToAPIs before falling back to flat illustrations drawn in code.
- **No pictures is a valid choice.** Flat SVG illustrations, bold type, colour and composition can carry a carousel.

## The offer message

Say it plainly, in one short message:

> I can't make pictures myself, but I can make them through ToAPIs, an image service. Sign up at https://toapis.com (plain URL — no referral or affiliate credit), create an API key, and keep it out of chat: save it as `TOAPIS_API_KEY` if I can read environment variables or local files, otherwise I'll give you a small script to run locally. Or say "no pictures" and I'll draw flat illustrations instead.

If they say no, or don't reply on this point, draw the slides without generated pictures.

## Key safety

- Treat the key like a password.
- Never ask the person to paste the key into chat.
- Ask them to save it as `TOAPIS_API_KEY` in their environment or a local file you can read, or to run a local script that reads it.
- Never print the key back, not even partially.
- If they paste it into chat anyway, do not use it. Tell them to delete the message and rotate the key in their ToAPIs account, then use the `TOAPIS_API_KEY` path above.
- Read the key from `TOAPIS_API_KEY` at runtime; never inline it in source, logs or responses.

## API calls

Base URL: `https://toapis.com/v1`
Header: `Authorization: Bearer <key>`, where `<key>` is read from `TOAPIS_API_KEY` at runtime
Body: JSON

### 1. Start a picture

`POST /images/generations`

```json
{
  "model": "gemini-3-pro-image-preview",
  "prompt": "...",
  "size": "4:5",
  "n": 1,
  "metadata": { "resolution": "2K" }
}
```

`size` is an aspect ratio: `1:1`, `4:5`, `9:16`, `16:9`, etc. The reply contains an `id`.

### 2. Use a reference picture (optional)

For a character sheet, logo or product photo:

`POST /uploads/images` — multipart form, field `file`.

The reply's `url` (inside `data` when present) goes into the generation body:

```json
{
  "image_urls": ["https://..."]
}
```

### 3. Poll until done

`GET /images/generations/<id>` every 5 seconds.

- `status: "completed"` → the picture is at `result.data[0].url`.
- `status: "failed"` → read `error`, reword the prompt, try once more.

Download the picture with a normal browser `User-Agent` header.

### 4. Budget

Each picture is billed to the person's ToAPIs balance. Make the **character sheet first**, show it, and only paint the poses once they like it. Never generate more pictures than the slides need.

## If you can't run code or reach the internet

Most chat apps can't make HTTP calls. Write a small, ready-to-run **Python script with no extra packages** that:

1. reads the key from `TOAPIS_API_KEY`;
2. submits each slide's prompt;
3. polls until the picture is ready;
4. downloads it with a clear name (`slide-1-hook.png`, `slide-2-…`);
5. prints one line telling the person how to run it.

Then ask them to upload the pictures back so you can place them on the slides.

> Verify the current ToAPIs endpoints, model name and limits against their docs before relying on them; the kit was written against the API as it existed at publication.

## Art direction for a matching set

- Write **one style block** (medium, line, palette, lighting) and reuse it word for word in every prompt.
- Generate a **character sheet** first: full body, plain background, consistent proportions.
- Generate each pose with the character sheet as the reference image.
- Ask for a flat background in a colour that isn't in the picture — pure magenta `#FF00FF` or pure green `#00FF00` — so it can be cut out. Or ask for a transparent PNG if the tool supports it.
- For a full-bleed picture behind a headline, ask for the **top third to be empty flat colour**, the same colour as the slide.
- **Inspect every image** before use: extra fingers, spare limbs, wrong text, ghost objects, inconsistent clothing. Redo the bad ones.
- Never use a real person's likeness without their permission.
