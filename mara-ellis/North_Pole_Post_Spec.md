# North Pole Post

Implementation specification for a private, self-hosted Christmas letter app for Anna and Cora.

## 1. What the girls experience

Sunflower and Pickle have taken over the girls’ old iPad. Each morning it receives two envelopes from the elves, one for Anna and one for Cora. A girl taps her envelope, solves one quick addition or subtraction problem, and opens a letter and a picture from that day’s adventure. The picture and letter stay available on the iPad after the first unlock. Each girl opens her own envelope.

The first season runs **December 1–25, 2026**, in **America/New_York**. The default delivery time is **6:00 a.m. local time**, configurable by the parent. Athena produces and publishes the content. The app handles delivery, puzzles, and reading. Ship a single small service that Greg can run on the household Mac mini with Docker Compose. The girls open it from a Safari Home Screen shortcut.

**Christmas Day.** Each girl’s last envelope opens a farewell letter, an image, and an illuminated invitation to **North Pole Explorer** in **Snowdrop Island**. The app reveals a parent-configured destination after the final envelope opens. Building and integrating the game itself is a separate project.

## 2. Design direction

### The iPad looks like the elves got to it overnight

Treat the whole app as a little Christmas post office Sunflower has organized and Pickle has interfered with. The home screen should look warm and handmade at first glance, with evergreen framing, a strand of soft gold lights, and two parchment envelopes waiting to be picked up. Give the page only three pieces of prominent copy: **North Pole Post**, **Today’s mail** with the date, and the girls’ names. Let the stamped envelopes and handwritten accents carry the premise.

The visual reference is a Christmas picture book photographed in lamplight. Use paper grain, restrained red-and-cream parcel stripes, dark pine, gold foil, torn-paper edges, and a little crookedness in decorative stamps. Use a festive serif in headings and a plain, highly readable face for letters and numbers. Illustrate the decorations and keep the interface sparse. The daily picture is the main visual reward.

| Design role | Direction |
| --- | --- |
| Background | Deep evergreen `#112C24` with a soft vignette and a faint pine texture. |
| Paper and writing | Warm parchment `#FFF4DC` with dark pine ink `#203128`. Use a readable body font near 20 px with generous leading and left alignment. |
| Seals and main buttons | Cranberry `#8C2538` with cream text for Anna. Deep spruce `#245846` with cream text for Cora. Both names remain visible in all states. |
| Highlights | Candle gold `#E7BE69` for lights, foil and the finale. Pair with dark ink when it serves as a text background. |
| Two envelope marks | Anna gets a candy-cane stamp and Cora a little wooden-bear stamp, both callbacks to past elf adventures. The stamp and name carry identity alongside color. |
| Typography | Use a local or system serif with a friendly shape for display and a system sans for copy, puzzle numerals and buttons. Use handwriting only for occasional elf asides. |

Bake a compact evergreen border and a few small decorative elements into the app using CSS or local illustrations. Local bundled assets keep the page usable if the Internet drops. Avoid a header full of links, a dashboard of empty calendar tiles, an animated snowfall layer, or decorative text competing with the letter. A couple of tiny paper details will do more than a wall of Christmas effects.

### Screen and state direction

| Screen or state | What to render and how it should feel |
| --- | --- |
| Home, new mail | Two big envelopes with full names and readable state labels such as **Ready to open**. At iPad width, the envelopes sit next to each other and dominate the screen. Below them is a quiet **Past letters** link. |
| Home, mail hasn’t arrived | Keep both places in the layout. Show **Still on the sleigh** on the envelopes. If the day’s mail is late, the archive is still usable. A short aside from Pickle is enough. Example “I might’ve put the stamps on the wrong side. Back soon.” |
| Math gate | The selected envelope comes forward and its wax seal becomes the focus. Show **Help lift the seal** and the equation, large enough to read quickly. The ready answer field and one obvious **Open letter** button come next. Show the recipient’s name and an obvious way back. |
| Wrong answer | Keep the same equation and keep the field usable. Show “Nearly! Give it another go.” Let the girl try again or tap **A little hint**. Keep the response gentle and free of penalty sounds or timers. |
| Successful unlock | A slight seal-lift or paper-opening transition, about 250–350 ms, then a letter on parchment. Provide an immediate reveal for reduced-motion users. Place the image at a generous size with the salutation and first lines visible on a typical iPad. Let the image keep its aspect ratio. |
| Letter open | Show date, **Dear Anna** or **Dear Cora**, the body, and an elf sign-off. Preserve intentional paragraph breaks. Keep a **Back to today’s mail** action easy to find. The home envelope changes to **Read again**. |
| Past letters | A compact list of dated delivered mail, grouped by child. Read letters reopen directly on the same browser. A missed letter still shows its own math gate. Omit future dates and their content. |
| Christmas Day | Keep the same flow through the math gate and letter. Below the sign-off, reveal a gold-framed **North Pole Explorer** invitation. If a destination is configured, the button reads **Go to Snowdrop Island**. With no destination, show the invitation and a gentle “Your expedition is almost ready” message with no dead button. |

**iPad details.** Target Safari on the actual old iPad first. Use document scrolling, stable height, flexible layouts, and ordinary HTML forms. Support both orientations and widths down to 320 CSS px. On narrower screens stack the envelopes. Touch targets should be at least 44 × 44 CSS px, inputs at least 16 px, and the main unlock button larger. Use visible focus, real button and heading semantics, a labeled numeric input, and an `aria-live` error or hint. A child should be able to reach the answer field and unlock button without precise taps. A standard numeric keypad is enough. Keep sound off by default, with no sound deliverable required.

## 3. The elves and their letters

**Sunflower** is Pickle’s sister. She has short black hair, a warm smile, and a red elf outfit with fluffy white trim. She notices when the girls are kind, honest or brave, enjoys borrowing toys and sharing snacks, and can be mischievous herself. Her voice is affectionate and observant.

**Pickle** is Sunflower’s brother, a slightly darker-complexioned North Pole elf in a traditional elf outfit. He met the girls in December 2025. He is curious, kind and adventurous, and his overconfidence can put him in funny predicaments. Give him an occasional crooked postscript or marginal drawing. His mischief should feel like a sibling joke, never a punishment for the girls.

The same overnight adventure can run through both letters. Each message needs something specific for its recipient, either a detail from that girl’s established interests or a different perspective on the same event. Prior details Athena can use include Cora’s piano and dancing, Anna’s competition dancing, the wooden black bear ornament, candy canes, and the time Sunflower took Bluey’s dad’s Jeep around Morgantown. Use year-to-year callbacks sparingly. Athena owns the story continuity and uses Greg’s family context for real-life details only when supplied or established. It should keep sensitive family memories out of ordinary adventure letters unless Greg asks to use them.

**Tone and length.** Aim for 80–160 words with short paragraphs and plain language a second grader can read. The Christmas Day farewell can be longer. Most images should illustrate a specific story beat, usually with the elves, props or a view of the setting. The picture should reinforce the joke or discovery in each letter. Start with evidence of an iPad takeover, such as Pickle wrapping the charger in ribbon and Sunflower leaving a proper stamp on the corner. Athena runs the story beyond that opening.

For writers, use the household’s [Sunflower and Pickle notes](https://chatgpt.com/library?file_id=libfile_fde3_f-48fe2e0ce9988191b08dc2281c6a86d2_1983c56d2db081919a6a4f1575ee2e5d&account_id=personal). Keep the production app free of this reference link and any private family context.

## 4. Calendar, math and unlock rules

- Use server time and the configured IANA timezone. A committed day becomes readable at its configured delivery time. Publishing future days is allowed. Today’s tile can show generic waiting copy before delivery or when a day is missing, with no payload details. Publishing today after delivery makes it available immediately. December 26 and later show a quiet farewell and the archive.
- One stable puzzle per child per date. Use addition and subtraction with operands and answers from 0 through 20, non-negative results, and two different equations per date. Choose from a curated bank with a reproducible assignment or persist generated assignments. Athena supplies prose and art only.
- Render the equation on the server and verify the integer answer there. Keep the expected answer out of HTML, JavaScript, hidden fields and JSON. A hint gives a strategy such as counting up or back. Keep retries quick and unlimited in normal use. After repeated rapid submissions, briefly throttle and return friendly copy. The parent can help by entering the answer on the same page.
- Opening a letter records success in SQLite for the current browser session and the exact child/date. Switching recipients leaves each child’s history intact. Reloads, server restarts and normal Safari launches on the same browser preserve it. A fresh browser or cleared website data starts over, which is fine for a one-iPad household. A Home Screen web app may get a separate browser session from Safari. Set it up on the iPad before the girls start and use that instance as their regular front door.
- Keep the full letter, its title, image, alt text and finale destination out of every pre-unlock response. Serve the image through a guarded same-origin route that repeats the date and unlock checks. It must also refuse a copied image URL when opened from a different browser without an unlock. Only generic UI assets live under the public static route.
- Add a local-only operator preview for Greg, such as a documented development fixture and disposable local time override. A production visitor cannot set time, unlock mail early, or preview content via a query parameter. Seed fixtures are opt-in and carry clearly fictional test copy.

## 5. Athena publishing contract

Publish one complete day for both girls in a single operation. Athena can schedule or prepublish from its own host. The Web app accepts a push and serves committed content without polling Athena or calling a text or image model.

### Endpoints

| Method and path | Result |
| --- | --- |
| `PUT /api/v1/days/{date}` | Authenticated multipart request. Atomically create the day and both letters, including both images. Return `201 Created` on first write. An identical retry returns `200 OK` with the same revision. |
| `GET /api/v1/days/{date}` | Authenticated readback. Return publication metadata and an `ETag`, or `404` if the day is missing. Support future dates for preflight. |
| `GET /healthz` | Reader listener only. Return a shallow readiness status without names, content, persistence paths, secrets or build metadata. |

For the publishing listener, all `/api/v1` routes require `Authorization: Bearer <token>`. Date is an exact `YYYY-MM-DD` calendar date within the configured season. Keep the request strict. Reject unknown or repeated fields, duplicate recipient IDs, unexpected multipart parts and extra JSON keys.

### Upload shape

The multipart file parts are **anna_image** and **cora_image**. The **manifest** part is UTF-8 JSON, accepted as a regular text field or with an application/json content type. Part order is immaterial. Both file parts are required. To reuse the same picture for each child, send the same bytes to both parts.

```json
{
  "letters": {
    "anna": {
      "title": "The midnight mailroom",
      "body": "Pickle put a ribbon around the charger last night. It looked wonderful until we tried to plug it in.\n\nWe found a better spot for the ribbon. Can you spot it in the picture?",
      "image_alt": "Two Christmas elves standing beside an iPad with a red ribbon tied around its charger.",
      "signed_by": "both"
    },
    "cora": {
      "title": "A mystery behind the screen",
      "body": "Sunflower rang our little bell to test the mailroom. Pickle thought it meant snack time and came running with two cookies.\n\nNow we have a bell for the mail and one very confused elf.",
      "image_alt": "An elf carrying two cookies while a second elf rings a little gold bell.",
      "signed_by": "both"
    }
  }
}
```

| Field | Validation and behavior |
| --- | --- |
| `title` | Nonempty plain text, trimmed, max 80 Unicode characters. |
| `body` | Nonempty plain text, max 4,000 Unicode characters, line breaks allowed. The app adds the salutation and sign-off. |
| `image_alt` | Nonempty plain text, max 220 Unicode characters. Alt text describes the uploaded image and is revealed with the letter. |
| `signed_by` | `sunflower`, `pickle` or `both`. App maps values to display names. |
| Image parts | Real JPEG or PNG, max 8 MiB each, with a hard 17 MiB request cap including multipart overhead. Decode and check dimensions before full pixel decode. Cap at 4,096 px per dimension and 12 megapixels. Re-encode raster bytes to JPEG, max 1,600 px on the long side, stripping source metadata. Normalize transparent pixels onto parchment. |

Canonicalize the validated manifest consistently for repeat writes. Fingerprint its canonical JSON and the original validated image bytes in fixed recipient order. Ignore multipart boundaries and filenames. Both inserts or updates happen inside one SQLite transaction. Store the fingerprint, an opaque revision and the commit timestamp. Keep the ETag in double quotes and use status-only metadata for verification.

```http
HTTP/1.1 201 Created
Content-Type: application/json
ETag: "1"
Cache-Control: no-store

{
  "date": "2026-12-01",
  "revision": "1",
  "committed_at": "2026-12-01T05:30:00Z",
  "available_at": "2026-12-01T11:00:00Z",
  "recipients": ["anna", "cora"]
}
```

The timestamps above are examples in UTC. Revisions are opaque strings and must increase uniquely for each changed write to the date. Authenticated GET returns the same shape. Compare an optional `If-Match` with the current revision before writing. Default behavior for a different payload on a committed date is `409 Conflict`. For a deliberate correction, Greg uses a separate operator bearer token and the current `If-Match: "revision"`. The publisher token can create days and confirm delivery. Requests using it with `If-Match` receive `403 Forbidden`. Enable operator corrections only when an operator token file is configured. Accept one quoted strong ETag in `If-Match`. Return `412 Precondition Failed` for a stale revision or a missing current day. Corrections preserve prior child unlocks. Transactions enforce these rules even for simultaneous calls.

```bash
curl --fail-with-body \
  --request PUT \
  --header "Authorization: Bearer ${ELF_PUBLISH_TOKEN}" \
  --form 'manifest=<manifest.json' \
  --form 'anna_image=@anna.jpg;type=image/jpeg' \
  --form 'cora_image=@cora.jpg;type=image/jpeg' \
  "${ELF_PUBLISH_BASE_URL}/api/v1/days/2026-12-01"
```

### Errors and retries

Return JSON shaped as `{"error":{"code":"invalid_manifest","message":"Short actionable diagnostic."}}`. Use status `400` for malformed dates, JSON and multipart, `401` for missing or invalid credentials, `403` for a publisher attempting a conditional replacement, `404` for absent readback, `409` for a changed existing day without replacement authorization, `412` for a failed precondition, `413` for payload limits, `415` for unsupported image types, `422` for invalid fields or images that fail decode or dimension checks, and `429` on rate limits. Use fixed messages for auth and unexpected failures. Never echo request bytes, full letter text or secret values into errors or logs.

Athena should prepare both letters and images before publishing. On timeout, transient server error or a lost response, retry with the same manifest and image files, with bounded exponential backoff. Respect `Retry-After` where present. A metadata GET verifies delivery acceptance. Save the accepted date, revision and timestamp in Athena’s own story log. Surface authentication failures and content conflicts to Greg and keep the original daily packet ready for retry. Keep yesterday’s mails accessible while today’s is delayed.

## 6. Security, hosting and storage

**Small implementation.** Use a single Go service with `net/http`, `html/template`, embedded CSS and a small optional vanilla JavaScript file, plus SQLite through a maintained pure-Go driver. Package as a multi-stage Docker image and one Compose service with a mounted `/data` volume. Serve pages directly from the backend. Run as a non-root user, persist SQLite with a schema migration at startup and configure the busy timeout. Include IANA timezone data in the runtime. SQLite can hold the normalized images as BLOBs. At 50 images it is practical to keep the whole season in one database and back up letters, images and unlocks together. Make a consistent SQLite backup using SQLite’s backup facilities or while the service is stopped.

| Host configuration | Default and behavior |
| --- | --- |
| Reader listener | Docker container port `8080`. Publish to the Mac mini’s trusted LAN address only. Reserve that IP in the router or use a stable local hostname, for example `northpole.local` if Greg configures it. Share the reader address with the iPad. |
| Publisher listener | Separate router on container port `8081`. Publish host port `8788` on `127.0.0.1` only. Reader and publisher use separate HTTP routers. The reader router returns `404` for publishing paths. |
| Local Athena | Call the publisher over the host’s loopback address. An Athena agent in a separate container can use an explicitly scoped private Docker network, with the same token requirement. |
| Remote Athena | Use a private authenticated encrypted transport, such as an SSH port forward to the loopback listener or a private VPN with TLS and a publisher-only reverse proxy. Keep the host firewall and router from publishing either listener to the Internet. Keep credentials out of URLs. |
| Reader transport | Prefer HTTPS if an old iPad can already trust a private certificate or existing TLS endpoint. For the simple LAN setup, allow HTTP on the trusted household Wi-Fi and document that the browser cookie and letters rely on that network boundary. Set the Secure cookie flag for HTTPS deployments. |
| Config | `ELF_SEASON_YEAR=2026`, `ELF_TIMEZONE=America/New_York`, `ELF_DELIVERY_TIME=06:00`, `ELF_READER_ORIGIN`, `ELF_PUBLISH_TOKEN_FILE`, and optional `ELF_OPERATOR_TOKEN_FILE` and `ELF_FINALE_URL`. Document origins, volume permissions, ports and token rotation in the handoff README. |

**Publisher protection.** Generate at least 32 random bytes for the token and encode without spaces. Read it from a mounted secret file and keep the same credential in Athena’s secret configuration. Give Greg’s optional operator a separately generated credential of the same strength. Reject identical configured tokens. Fail startup if it is missing or empty. Rotate by replacing the secret and restarting the app and Athena’s publisher configuration. Use constant-time comparison of fixed-length digests, authenticate before reading multipart data, keep CORS disabled, apply bounded request sizes, timeouts and basic source-based rate limits. Document which trusted proxy, if any, may supply the client address. Never use untrusted forwarded headers. Log only route, outcome, date, revision and request ID for publishing. Encrypted transport for a remote publisher is a deployment requirement, even with a token.

**Reader protection.** Household network access is the reading boundary. There are no child accounts. The math gate is a playful per-browser gate inside that boundary. Use a high-entropy opaque HTTP-only session cookie with SameSite Strict and server-side unlock state. POST forms carry a session-bound CSRF token and the app enforces its configured origin for requests with an Origin header. Set a reasonable session expiry beyond the end of the season. Rate-limit answer bursts with the source and session in mind. Cookie state for one child/date never grants access to another. All letter content is escaped text with paragraph breaks. Use a restrictive same-origin content security policy, `X-Content-Type-Options: nosniff`, and no-store on all personalized, protected or unpublished-state responses. Keep scripts, images and fonts same-origin. Reader routes and static assets never expose publish credentials, unpublished drafts, other browser sessions, or a list of image filenames.

**Recommended reader routes.** `GET /` for today, `GET /past` for the archive, `GET /letters/{child}/{date}` for the letter or gate, `POST /letters/{child}/{date}/unlock` to verify an answer, and `GET /letters/{child}/{date}/image` for protected art. Use a redirect on successful form submission. If an invalid answer is submitted, render the same puzzle and preserve the session. Child keys are the two fixed slugs `anna` and `cora`. Serve protected bytes with their actual normalized MIME type.

**Finale destination.** Keep it parent-configured, separate from Athena’s content. Allow a same-origin absolute path or an approved HTTPS URL. Reject protocol-relative paths, credentials in a URL and active schemes. Render it only in each child’s unlocked December 25 letter. Opening it is an ordinary link and does not confer access inside the game itself. If the game eventually needs its own gated access or a native app handoff, that belongs in the game integration.

Security references for implementation: [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) and [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

## 7. Handoff and acceptance

Deliver the service, Dockerfile, Compose file, secret and configuration examples, single-command start instructions, one sample daily packet, and a README with iPad setup, Athena publishing, correction and backup procedures. Provide a way to open the first mail in a disposable development instance without waiting for December. Greg should be able to start the production instance from the README and add it to the old iPad’s Home Screen before the first morning.

| Check | Pass condition |
| --- | --- |
| First impression on actual iPad | In both orientations, Anna and Cora can identify their envelope immediately. The app looks like Christmas before mail is opened. No scrolling is needed to find the two names on a typical iPad screen. |
| Unlock and return | A child can tap her envelope, solve one problem, and read. A wrong answer leaves the same problem with a gentle hint available. Refresh and restart preserve that child’s unlock. |
| Separate letters and image gate | Opening Anna’s letter keeps Cora’s sealed. Direct image URLs, HTML and browser requests disclose nothing from locked or future letters. |
| Calendar | Verify just before and after the local delivery boundary. Check prepublication, late publication, missed days, December 25, and the post-season archive. |
| Publisher boundary | The LAN reader cannot reach publishing routes. Missing, bad and rotated tokens work as expected. The publisher token cannot replace a committed day, even with a valid ETag. A remote connection, if used, goes through the documented encrypted private route. |
| Atomicity | A bad second image commits neither letter. An identical retry keeps the revision. Concurrent conflicting writes yield one committed packet. Stale replacements fail and authorized corrections retain unlocks. |
| Upload and rendering | Fake image MIME, overlarge files, oversized pixel dimensions, script-like letter text and HTML injection attempts fail safely or display as text. The published reader JPEG has source metadata removed. |
| Finale | Anna and Cora each see the invitation only after solving their own final puzzle. Test both configured and absent destinations. |
| Parent recovery | A late generation leaves existing mail readable. Greg can seed a temporary test, see publishing failures, rotate the token and restore a backup using the README. |

Keep the first release to the two children, one season, daily images and letters, a simple archive, and the Christmas Day handoff. Retain the same iPad flow through December 25.

