# Phase 1 — Independent requirements review

**Project:** Eva Rós / bitesoap  
**Review date:** 22 December 2026  
**Overall assessment:** 🟡 Ready for visual prototyping and limited technical feasibility evaluation. Production architecture selection should remain open.

I reviewed all five documents in their entirety.

| Document | Assessment |
|---|---|
| [AGENTS.md](AGENTS.md) | Clear engineering principles and product constraints. |
| [PLAN.md](PLAN.md) | Sensible, evidence-driven development approach with a deliberately small initial milestone. |
| [Website brief](docs/Eva_Ros_Website_Brief.md) | Strong discovery document that captures the artist's intentions and distinguishes several proposals from confirmed needs. |
| [REQUIREMENTS.md](docs/REQUIREMENTS.md) | Good functional baseline. Several business rules and operational requirements need further definition. |
| [USER_STORIES.md](docs/USER_STORIES.md) | Strong initial verification scenarios. Coverage is concentrated on successful workflows, with gaps around failure, recovery and exceptional states. |

No files were modified, no dependencies were installed, and no application code was created. This is a documentation review. No website or editor testing was performed.

---

# 1. Executive summary

The project has a coherent product vision and a sensible MVP boundary. Its strongest characteristic is the recognition that **Eva's ability to maintain the website independently is a fundamental product requirement.**

The largest risks are concentrated in content management, publication rules, bilingual editing and long-term ownership.

The current documentation is sufficiently developed to begin learning through prototypes. Attempting to resolve every outstanding question before prototyping would introduce unnecessary delay.

However, several decisions could materially affect which technical approaches are viable. Those decisions should be resolved before committing to a production architecture.

## Findings overview

| Resolution stage | High | Medium | Low | Total |
|---|---:|---:|---:|---:|
| Before architecture selection | 8 | 2 | 0 | 10 |
| During prototyping | 4 | 8 | 0 | 12 |
| During implementation | 2 | 7 | 1 | 10 |
| Optional future improvements | 0 | 0 | 5 | 5 |
| **Total** | **14** | **17** | **6** | **37** |

Severity reflects the potential consequence of leaving an issue unresolved.

- **High** — Could invalidate an architectural choice, compromise a core workflow, expose private content or materially undermine the launch.
- **Medium** — Could cause inconsistent behavior, avoidable rework or significant usability problems.
- **Low** — A refinement or improvement with limited immediate impact.

Finding IDs below are review references. They do not replace existing requirement or story IDs.

## What is already particularly strong

- Independent homepage curation is explicitly recognized.
- Artwork identity and availability are shared across languages.
- The distinction between an inquiry and a confirmed reservation is understood.
- Exhibition announcements can precede confirmed dates.
- The plan requires testing a real editor with Eva.
- The initial trial uses fictional content and avoids live communications.
- Checkout, payments, customer accounts and automated scheduling are explicitly deferred.
- The project correctly identifies the first publicity deadline as more important than the exhibition opening date.

These principles should be preserved.

---

# 2. Issues to resolve before architecture selection

These findings do **not** prevent visual prototyping or reversible technical experiments. They should be resolved before selecting the production architecture.

## A-01 — Bilingual publication policy is undefined

**Severity:** High  
**References:** FR-07, FR-08, US-05, US-06, PLAN.md decision log  
**Stakeholder decision:** Yes — Eva and Lovisa

The documents intentionally leave missing translations unresolved. This is reasonable for a fully populated prototype, but the decision affects the content model and editorial workflow.

Consider Eva publishing a painting with an Icelandic description and no English translation.

Possible behaviors include:

- Prevent publication until both translations exist.
- Publish the work with the Icelandic description in both languages.
- Publish both versions while omitting the untranslated description.
- Publish only the completed language version.

Each creates different editorial and visitor experiences.

**Recommendation**

Define which content must be translated, which can be shared and which can be omitted.

| Content | Recommended treatment |
|---|---|
| Artwork identity and reference | Shared |
| Images and image order | Shared |
| Price, currency and dimensions | Shared |
| Availability | Shared |
| Artwork title | Shared or translated, depending on Eva's preference |
| Descriptions and captions | Localized where supplied |
| Image alternatives | Localized where appropriate |
| Navigation, actions and status labels | Fully translated |
| Event dates and times | Shared values with localized presentation |

My provisional recommendation is to allow publication without optional translated descriptions, provided visitors still receive a coherent experience in their selected language.

Test that assumption with Eva. Requiring two complete descriptions for every upload may discourage her from maintaining the site.

---

## A-02 — Inquiry delivery has materially different implications

**Severity:** High  
**References:** FR-04, FR-05, US-03, NFR-06  
**Stakeholder decision:** Yes — Eva

The brief proposes prefilled email and Instagram messages. The requirements leave open whether visitors must be able to submit an inquiry directly through the website.

These approaches introduce different responsibilities.

| Capability | Email draft / Instagram | Website submission form |
|---|---|---|
| Website processes correspondence | Generally unnecessary | Required |
| Message delivery handling | External application | Website responsibility |
| Spam protection | Primarily external | Required |
| Submission failure handling | Limited | Required |
| Personal data handling | Reduced | Increased |
| Ongoing operational overhead | Lower | Higher |

**Recommendation**

Ask Eva whether opening an email draft and providing copyable Instagram details satisfies her actual workflow.

If it does, retain that approach for the MVP. A direct submission form should require a demonstrated benefit that justifies its additional responsibilities.

The receiving email address can be decided later.

---

## A-03 — Availability rules are incomplete across artwork types

**Severity:** High  
**References:** FR-04, FR-11, FR-12, FR-15, FR-16, US-08–US-10  
**Stakeholder decision:** Yes — Eva

The requirements describe possible states, but they do not completely specify which actions are permitted in each state.

For example:

- Can someone inquire about a reserved painting?
- Can a visitor request a commission inspired by a sold garment?
- Is an exhibition-only painting available for reservation?
- Can prints be requested while an original is reserved?
- Can commission availability be disabled independently?

The distinction between publication, availability and inquiry eligibility needs to be explicit.

**Recommendation**

Approve a small business-rule matrix before committing to the content model.

The following is a proposed starting point.

| Work and state | Exact-item request | Other permitted inquiry |
|---|---|---|
| Available painting | Yes | Print if offered |
| Reserved painting | No | Print if offered |
| Sold painting | No | Print if offered |
| Display-only painting | No | Print if offered |
| Available flash | Yes | Custom tattoo |
| Reserved flash | No | General contact |
| Completed tattoo | No | New custom tattoo |
| Available garment | Yes | Custom garment if offered |
| Sold garment | No | Custom garment if offered |

General contact remains available throughout.

Eva should confirm the table, especially exhibition sales and reservations.

---

## A-04 — Flash completion and completed tattoo identity are ambiguous

**Severity:** High  
**References:** FR-01, FR-02, FR-12, US-01, US-09  
**Stakeholder decision:** Yes — Eva

US-09 states that a completed flash design can appear as portfolio work.

It is unclear whether the completed tattoo is:

1. The existing flash design with a changed status and additional photographs.
2. A separate portfolio entry connected to the original design.
3. A replacement for the original flash entry.

This matters because a drawing and a photograph of a tattoo on a client may have different publication permissions, images and descriptions.

**Recommendation**

Ask Eva how she wants visitors to see completed flash.

For the simplest approach, evaluate retaining a single identity with a completed status and optional approved photographs. Verify whether Eva needs to publish the drawing and completed tattoo independently before adopting that model.

A completed design must remain unavailable for repeat requests in every case.

---

## A-05 — Homepage independence has an unresolved boundary

**Severity:** High  
**References:** AGENTS.md, FR-01, FR-10, US-01, US-06, US-07  
**Stakeholder decision:** Yes — Eva

There is a subtle inconsistency between the documents.

AGENTS.md requires publishing new work to leave the homepage unchanged unless Eva explicitly features it.

The brief proposes homepage cards for populated categories. US-01 expects visitors to reach populated categories from the homepage.

Consider the current test fixture. Eva publishes P-01, the first painting.

The featured selection remains unchanged, satisfying US-06. However, a new Paintings category card might automatically appear on the homepage.

The existing acceptance test would pass even though the homepage changed.

Another example is a category card that automatically adopts the newest artwork as its cover.

**Recommendation**

Explicitly define which homepage elements Eva controls.

| Homepage element | Proposed behavior |
|---|---|
| Featured works | Manually selected and ordered |
| Category cover images | Manually selected |
| Category visibility | Explicitly agreed rule |
| Event announcement | Manually activated |
| Recently added work | No automatic homepage insertion |
| Withdrawn featured work | Automatically removed safely |

Add an acceptance test covering publication of the first work in a previously empty category.

---

## A-06 — Draft privacy and media visibility need stronger requirements

**Severity:** High  
**References:** FR-08, NFR-06, US-06, website brief  
**Stakeholder decision:** Yes — Eva and Lovisa for publication boundaries

NFR-06 correctly requires unpublished content to remain inaccessible through public pages and data responses.

The brief also discusses a potential editing approach with publicly accessible datasets and media URLs.

These positions may be incompatible depending on the chosen service and configuration.

A photograph attached to a draft may remain accessible through its direct URL, even if the draft does not appear in the gallery.

**Recommendation**

Define the required protection for each content class.

| Content class | Required treatment |
|---|---|
| Published artwork | Public |
| Approved web copies awaiting publication | Decide whether direct public accessibility is acceptable |
| Draft descriptions and event information | Private until published |
| Embargoed exhibition material | Outside public storage |
| Client correspondence | Outside the portfolio |
| Permission records and original files | Separately controlled |

Evaluate candidate editing approaches against these boundaries.

The current requirement should remain in force unless explicitly revised through stakeholder agreement.

---

## A-07 — Editorial permissions and ownership are insufficiently defined

**Severity:** High  
**References:** FR-08, FR-09, NFR-06, NFR-07, US-06  
**Stakeholder decision:** Yes — Eva and Lovisa

The documentation discusses separate access and ownership but does not establish the minimum permissions Eva actually needs.

An artist who only wants to upload photographs should not routinely encounter controls for technical configuration, credentials, account deletion or infrastructure.

A platform may technically support editing while presenting an unsuitable administration interface.

**Recommendation**

Define responsibilities before assessing editor suitability.

| Responsibility | Proposed owner |
|---|---|
| Publish and withdraw content | Eva |
| Manage prices and availability | Eva |
| Curate homepage | Eva |
| Maintain event information | Eva |
| Domain and billing ownership | Eva |
| Technical configuration | Lovisa initially |
| Updates and recovery support | Agreed support owner |

Determine whether restricted editorial permissions are mandatory or whether a simplified interface with broader underlying access is acceptable.

Include separate accounts and recovery arrangements in the evaluation.

---

## A-08 — Budget and operating model are unresolved

**Severity:** High  
**References:** NFR-07, PLAN.md, website brief — Launch and costs  
**Stakeholder decision:** Yes — Eva and Lovisa

The brief contains useful illustrative prices. It does not establish an accepted operating budget.

A low advertised subscription price does not establish the long-term cost of operating the portfolio.

Potential recurring costs include:

- Domain registration and renewal.
- Hosting and editor subscriptions.
- Image storage and delivery.
- Professional email.
- Bilingual publishing features.
- Backup and recovery.
- Technical maintenance and support.
- Migration if service limits or pricing change.

The brief's prices should remain illustrative until rechecked during evaluation.

**Recommendation**

Agree on:

- A comfortable annual budget.
- An upper spending limit.
- Whether paid maintenance is acceptable.
- How much ongoing technical assistance Lovisa can provide.
- What happens if Lovisa is unavailable.

Compare candidate approaches over a realistic operating period, including support effort and likely portfolio growth.

---

## A-09 — Extensible categories may introduce unnecessary complexity

**Severity:** Medium  
**References:** FR-01, FR-11, FR-15, US-01, US-10  
**Stakeholder decision:** Yes — Eva

FR-01 makes support for future categories a Must.

It is unclear whether this means Eva must be able to create arbitrary categories independently or whether the website should accommodate additional known categories as work becomes available.

These are materially different requirements.

A completely configurable category system could introduce unnecessary complexity for an artist with limited technical experience.

**Recommendation**

Confirm the distinction between:

- Adding work to existing categories.
- Enabling clothing and jewelry when content is ready.
- Creating an entirely new type of work.
- Defining new fields and availability rules.

Start by evaluating the known categories. Require unrestricted category creation only if Eva expects to use it.

---

## A-10 — Exhibition sales policy affects the content model

**Severity:** Medium  
**References:** FR-04, FR-06, FR-11, US-04, US-08  
**Stakeholder decision:** Yes — Eva

The brief states that original paintings are initially intended for sale at the exhibition.

The general requirements also allow an available painting to receive a direct inquiry.

It is unclear whether a painting displayed before the exhibition may be:

- Purchased in advance.
- Reserved in advance.
- Discussed without any commitment.
- Displayed solely as exhibition information.

The final prices and sales arrangements can wait. The range of behavior that the portfolio must support should be understood earlier.

**Recommendation**

Confirm whether the proposed display-only state and general contact route are sufficient.

Avoid creating a specialized exhibition sales system unless Eva identifies a concrete need.

---

# 3. Issues to resolve during prototyping

These findings are best investigated through visual examples, realistic content and observed editorial tasks.

## P-01 — Mobile editing success criteria are too narrow

**Severity:** High  
**References:** FR-09, NFR-01, US-06, US-07, US-09  
**Stakeholder decision:** Yes — Eva validates the experience

NFR-01 assesses independent painting publication and flash reservation.

Eva will also need to perform tasks that are potentially more difficult on a phone.

**Recommendation**

Extend the observed phone trial to include:

| Task | Expected outcome |
|---|---|
| Add a painting | Published in the correct category |
| Upload several photos | Correct orientation and chosen cover |
| Correct a mistake | Existing work updated |
| Remove an image | No broken gallery or cover |
| Reorder featured works | Intended order persists |
| Mark flash reserved | Both languages update |
| Release flash | Request action returns |
| Publish an undated event | No invented information |
| Update the exhibition | Existing link survives |
| Withdraw content | Public content disappears safely |

Record completion, errors, assistance and points of confusion.

Avoid imposing arbitrary time limits before observing Eva's natural workflow.

---

## P-02 — Photo upload and preparation workflow is missing

**Severity:** High  
**References:** FR-03, FR-09, NFR-04, US-02, US-06  
**Stakeholder decision:** Yes — Eva confirms acceptable workflow

The requirements assume photographs are ready for upload.

Eva may routinely select large photographs directly from her phone. Requiring her to resize, convert, rename or otherwise prepare each image externally could undermine the entire editorial experience.

**Recommendation**

Test realistic phone photographs, including:

- Portrait and landscape orientations.
- Large files.
- Common phone image formats, including HEIC where applicable.
- Multiple image selection.
- Incorrectly oriented photographs.
- Interrupted uploads.
- Changing and removing the cover.

Establish what preparation happens automatically and what Eva must do herself.

Require clear feedback when an upload fails.

---

## P-03 — Recovery from editing mistakes is underspecified

**Severity:** High  
**References:** FR-08, NFR-01, US-06  
**Stakeholder decision:** Yes — Eva validates recovery behavior

US-06 includes correcting a caption and withdrawing work. It does not address common accidental actions.

Examples include:

- Closing the editor during an upload.
- Accidentally removing a photograph.
- Publishing incomplete information.
- Withdrawing the wrong work.
- Losing connectivity while saving.
- Accidentally changing a reservation.

**Recommendation**

Evaluate whether Eva can identify and recover from mistakes without technical assistance.

Prefer understandable save states, reversible actions and clear confirmation for consequential changes.

Include at least one deliberate failure and recovery scenario in the real-editor trial.

---

## P-04 — Inquiry communication is insufficiently explicit

**Severity:** High  
**References:** FR-04, FR-05, FR-12, US-03, US-09  
**Stakeholder decision:** Yes — Eva approves wording

US-03 verifies that closing the draft does not create a booking.

It does not explicitly verify that visitors understand that submitting a request still requires Eva's confirmation.

Opening an external email application may also confuse visitors about whether a message has been sent.

**Recommendation**

Test visitor understanding of:

- What the action does.
- Whether a message has been sent.
- Whether the item is reserved.
- Who confirms availability.
- How tattoo dates are agreed.

Suggested wording for evaluation:

> Request this design  
> Eva will confirm availability and arrange a date with you directly. Sending a request does not reserve the design.

Review equivalent Icelandic wording with Eva.

---

## P-05 — Homepage edge cases are missing

**Severity:** Medium  
**References:** FR-10, FR-13, US-07  
**Stakeholder decision:** Yes — Eva reviews the preferred fallback

The stories cover one and multiple featured works. They omit zero featured works and several related situations.

**Recommendation**

Prototype these states:

- No featured works.
- One featured work.
- Multiple featured works.
- The final featured work is withdrawn.
- The selected cover image is removed.
- A featured artwork becomes sold or reserved.
- A category becomes empty.

The homepage must remain usable without automatically featuring an unselected work.

A sold painting should not necessarily disappear from a curated selection.

---

## P-06 — Artist identity and biography lack a dedicated story

**Severity:** Medium  
**References:** FR-01, NFR-05, US-01, website brief — Artist  
**Stakeholder decision:** Yes — Eva

The brief identifies an artist biography, the relationship between Eva Rós and bitesoap, an artist statement and selected exhibition history.

The requirements mostly reduce this to displaying both names.

A visitor may recognize the names while still failing to understand the artist or her different practices.

**Recommendation**

Add a visitor story for discovering the artist and confirm which biographical content is required for launch.

The presentation can be a dedicated page or an integrated section. That decision belongs in visual prototyping.

---

## P-07 — General contact and gallery invitations lack sufficient coverage

**Severity:** Medium  
**References:** FR-05, US-03  
**Stakeholder decision:** Yes — Eva confirms contact preferences

The brief identifies galleries as an important audience. Their needs receive only a small part of a general inquiry story.

**Recommendation**

Add acceptance criteria verifying that a visitor can:

- Find contact details without opening an artwork.
- Identify the appropriate address for an exhibition invitation.
- Copy the email address.
- Follow the correct Instagram account.
- Contact Eva without supplying unnecessary booking information.

A dedicated gallery submission form is unnecessary unless Eva requests it.

---

## P-08 — Exhibition lifecycle is incomplete

**Severity:** Medium  
**References:** FR-06, FR-14, FR-17, US-04  
**Stakeholder decision:** Yes — Eva

The current lifecycle includes upcoming, current and past events.

It does not address:

- Postponed exhibitions.
- Cancelled exhibitions.
- Dates known before hours are confirmed.
- A featured event that has finished.
- Multiple upcoming events.
- The absence of upcoming events.

**Recommendation**

Prototype an undated event, a confirmed event and a changed or postponed event.

Determine whether Eva prefers manually changing event status or having dates control visibility.

A simple manual workflow may be sufficient for the expected exhibition frequency.

---

## P-09 — Category and artwork presentation need stronger content stress tests

**Severity:** Medium  
**References:** FR-01–FR-03, NFR-02, NFR-04, US-01, US-02  
**Stakeholder decision:** No — design and engineering verification

The proposed fixture is appropriate for validating basic functionality. It is too small to establish how a portfolio will look as it grows.

**Recommendation**

Use additional fictional records for visual testing, covering:

- A category with one work.
- A category with many photographs.
- A tattoo-heavy portfolio.
- Unusually tall and wide compositions.
- Long and short titles.
- Missing descriptions and prices.
- Several images for one work.

These fixtures need not expand the initial real-editor trial.

---

## P-10 — Internationalization checks are incomplete

**Severity:** Medium  
**References:** FR-07, NFR-02, US-05  
**Stakeholder decision:** Yes — Eva reviews terminology and translation quality

The current examples are a good beginning but do not fully exercise Icelandic typography or localized content.

**Recommendation**

Include:

- `Á á É é Í í Ó ó Ú ú Ý ý Þ þ Æ æ Ö ö Ð ð`
- `Sérpöntun`
- `Hafa samband`
- `Viðburðir`
- `Húðflúr`
- Long event titles and descriptions.
- Uppercase and lowercase navigation.
- Every proposed typeface and font weight.
- Dates, currency, dimensions and availability labels.
- Localized inquiry text and copyable details.

Ensure language switching retains the same content identity even where titles differ.

Confirm the default language during the trial. Language preference persistence can be decided separately.

---

## P-11 — Accessibility requirements need an explicit baseline

**Severity:** Medium  
**References:** NFR-02, NFR-03, FR-13, US-02, US-07  
**Stakeholder decision:** No — recommended engineering baseline

The existing accessibility checks cover several important areas but omit measurable expectations for contrast, text resizing, touch controls and other interactions.

The proposed dark visual design and expressive typography increase the importance of these checks.

**Recommendation**

Adopt WCAG 2.2 Level AA as a proposed accessibility target and evaluate the relevant criteria throughout design and implementation.

Include prototype checks for:

- Text and control contrast.
- Keyboard navigation and visible focus.
- Touch target sizes and spacing.
- Text resizing and narrow layouts.
- Meaningful image alternatives.
- Status information conveyed through text as well as color.
- Correct page language.
- Reduced motion.
- Accessible image viewing and dismissal.
- Persistent navigation that does not obscure content or focus.

Validate these in both languages.

---

## P-12 — Automatic image rotation may be unnecessary

**Severity:** Medium  
**References:** FR-13, NFR-03, US-07, website brief  
**Stakeholder decision:** Yes — Eva

The rotating homepage is a design proposal classified as Should.

Rotation introduces additional accessibility, image loading, interaction and editorial considerations.

The underlying requirement is to give Eva control over which works visitors see first.

**Recommendation**

Compare two visual treatments using the same selected works:

1. A rotating selection with accessible controls.
2. A strong static opening image with additional curated work immediately visible.

Ask Eva which communicates the intended identity more effectively.

Retain automatic rotation only if it demonstrably improves the experience.

---

# 4. Issues that can be resolved during implementation

These requirements should be recorded before their associated features are implemented. They do not need to block the initial prototype.

| ID | Severity | References | Issue and recommended resolution | Stakeholder decision |
|---|---|---|---|---|
| **I-01** | High | FR-08, NFR-06, NFR-07 | **Access protection.** Signed-out testing alone does not completely define editing permissions. Verify authorization for content changes, media access and preview access. Require separate accounts and appropriate account protection. | No, once roles are agreed |
| **I-02** | High | FR-03, FR-08, NFR-06 | **Client photographs and withdrawal.** Define who confirms publication permission, how requested removal is handled, and how associated media and cached copies are addressed. Inspect uploaded images for unnecessary location metadata. Keep permission records separately. | Yes — Eva |
| **I-03** | Medium | FR-11, FR-12, US-09 | **Availability freshness.** Define an acceptable delay between Eva changing a status and visitors seeing it. Verify galleries, featured items, direct links and both languages. Existing external drafts cannot be recalled, so personal confirmation remains essential. | Yes — acceptable delay |
| **I-04** | Medium | NFR-07, US-06 | **Backup and recovery.** Define what is backed up, frequency, responsibility and restoration procedures. Demonstrate recovery of a sample work and its photographs. | Yes — acceptable loss and cost |
| **I-05** | Medium | FR-02, FR-06, FR-18, US-02, US-04, US-11 | **Stable links.** Verify that changing titles, categories, translations and event details preserves existing published links. Define intentional behavior for withdrawn content. | No |
| **I-06** | Medium | NFR-04, US-02 | **Performance targets.** “Appropriately sized previews” is subjective. Establish measurable loading and image-transfer targets using representative portfolio content, phone hardware and network conditions. | No |
| **I-07** | Medium | FR-07, NFR-05, US-01, US-05 | **Search and sharing.** Define localized page titles, descriptions, language metadata and link previews. Verify both artist names and ensure unpublished content is excluded from public discovery mechanisms. | Yes — approved wording |
| **I-08** | Medium | FR-03, FR-08, FR-11, US-06, US-08 | **Validation rules.** Define required fields, unique references, valid prices, currency handling, image requirements and date validation. Allow drafts to remain incomplete. Show understandable validation messages. | Partial — business fields |
| **I-09** | Medium | FR-04, FR-05, US-03 | **Live inquiry verification.** The simulated trial cannot prove delivery. Add pre-launch tests for actual email composition, special characters, long links, Instagram copying and unavailable email applications. Include delivery and failure tests if a form is selected. | Yes — authorized test destination |
| **I-10** | Low | NFR-02, NFR-03 | **Browser and device coverage.** Define supported browsers and representative mobile, tablet and desktop sizes. Include Eva's actual editing device and test landscape orientation and zoom. | No |

## Additional implementation consideration

If a website submission form, analytics service, tracking mechanism or embedded third-party content is introduced, assess its privacy and operational requirements before enabling it.

The current MVP does not establish a need for any of those capabilities. Their inclusion should be deliberate.

---

# 5. Optional future improvements

These should remain outside the MVP unless later discovery demonstrates a stronger need.

| ID | Severity | References | Improvement and recommendation | Stakeholder decision |
|---|---|---|---|---|
| **F-01** | Low | FR-01, US-01 | **Advanced filtering and search.** Introduce only when portfolio size makes ordinary category browsing insufficient. | Yes |
| **F-02** | Low | FR-06, FR-17, US-04 | **Exhibition catalogs.** Associate selected works with an exhibition and preserve a curated historical catalog if Eva finds it valuable. | Yes |
| **F-03** | Low | FR-18, US-11 | **QR code generation.** Stable URLs are valuable immediately. An integrated QR generator is unnecessary until the exhibition workflow justifies it. | Yes |
| **F-04** | Low | NFR-07 | **Editorial history.** Consider enhanced revision history and rollback if ordinary recovery features prove insufficient. | Yes |
| **F-05** | Low | FR-04, FR-05 | **Commission availability controls.** Allow Eva to temporarily pause selected commission types if inquiry volume eventually warrants it. | Yes |

I would keep online checkout and automated appointment scheduling explicitly deferred under FR-19 and FR-20. Neither is necessary to address the identified MVP gaps.

---

# 6. Missing user stories

The current eleven stories provide good foundational coverage.

I recommend adding the following stories or incorporating their acceptance criteria into existing stories. The proposed IDs are provisional.

## US-12 — Learn about the artist

**Priority:** Must if biographical content is confirmed for launch  
**References:** NFR-05, website brief — Artist

> As a visitor who knows Eva through one of her artistic practices, I want to understand who she is and how her work under both names is connected.

**Proposed acceptance criteria**

- Both names are associated with the same artist.
- A short artist introduction is available in Icelandic and English.
- Visitors can navigate from the introduction to the relevant work.
- Missing optional artist statement or exhibition history creates no empty sections.

---

## US-13 — Contact Eva without selecting a work

**Priority:** Must  
**References:** FR-05, US-03

> As a gallery representative or prospective client, I want to contact Eva directly without selecting a particular artwork.

**Proposed acceptance criteria**

- Contact information is reachable through the main navigation.
- The email address is selectable and copyable.
- The Instagram link opens the intended account.
- Neither a work reference nor tattoo booking details are required.
- The contact experience is available in both languages.

---

## US-14 — Recover from an interrupted or incorrect edit

**Priority:** Must  
**References:** FR-08, FR-09, NFR-01, NFR-07

> As Eva, I want to recover from a mistake or interrupted edit so I can maintain the website confidently without technical assistance.

**Proposed acceptance criteria**

- A failed save does not replace the last successfully published version.
- Eva can determine whether an edit has been saved.
- An unsuccessful upload displays understandable recovery instructions.
- Eva can correct a published mistake.
- Eva can restore a withdrawn item where restoration is supported.
- An interrupted edit does not create duplicate public records.

---

## US-15 — Manage a unique original

**Priority:** Must  
**References:** FR-11, US-08, US-10

> As Eva, I want to update the availability of an original piece without removing its portfolio entry or changing unrelated offers.

**Proposed acceptance criteria**

- Eva can change availability from her phone.
- The updated state applies to both languages.
- Unavailable originals lose their exact-item request action.
- Print eligibility remains independent.
- Publication and homepage selection remain unchanged unless Eva changes them.
- Visitors cannot change availability.

This closes the gap between the current visitor-oriented US-08 and the artist-oriented flash management in US-09.

---

## US-16 — Maintain bilingual work without duplicate administration

**Priority:** Must  
**References:** FR-07–FR-09, US-05, US-06

> As Eva, I want to maintain one artwork in both languages without uploading photographs or entering shared information twice.

**Proposed acceptance criteria**

- One work contains both language versions.
- A shared price, image or availability change is made once.
- Editing an Icelandic description leaves the English description intact.
- Missing translations follow the approved publication policy.
- Eva can identify missing translations before publication.
- Adding a translation preserves existing links and availability.

---

## US-17 — View current exhibition information

**Priority:** Must  
**References:** FR-06, US-04

> As an exhibition visitor, I want to find accurate information about Eva's upcoming show so I can plan my visit.

**Proposed acceptance criteria**

- An upcoming exhibition is discoverable without knowing its URL.
- Unconfirmed information is clearly omitted or identified.
- Confirmed venue, dates, opening hours and directions are displayed when supplied.
- Language switching retains the event.
- Updated event information appears at the previously shared address.
- Finished or cancelled events are not presented as ordinary upcoming exhibitions.

US-04 currently focuses on publishing an event. This story covers the visitor's corresponding goal.

---

## US-18 — Maintain editorial access and ownership

**Priority:** Must before launch  
**References:** NFR-06, NFR-07

> As Eva, I want to retain control of my website and regain access if technical support becomes unavailable.

**Proposed acceptance criteria**

- Account ownership and billing responsibilities are documented.
- Eva has an agreed recovery method.
- Eva and Lovisa have separate access arrangements.
- Routine publishing does not require source code changes.
- Backup, maintenance and renewal responsibilities are recorded.
- A documented method exists for obtaining a copy of portfolio content and media.

---

# 7. Acceptance criteria requiring correction

Several existing criteria are good intentions but would permit ambiguous or misleading test results.

| Reference | Current limitation | Recommended improvement |
|---|---|---|
| US-01 | A populated category can be reached, but the homepage publication boundary is unresolved. | Test the first published work in a previously empty category and compare the homepage before and after. |
| US-02 | “Supplied details” lacks a defined content contract. | Specify required and optional fields for each supported work type. |
| US-03 | Closing a draft verifies only one path. | Verify opening, abandoning and completing an inquiry never changes public availability. Test visitor understanding of confirmation. |
| US-04 | Adding dates and venue covers the successful path. | Add changed dates, postponed events, expired announcements and the no-events state. |
| US-05 | Fully translated fixtures conceal missing translation behavior. | Add a deliberately incomplete bilingual record once the policy is agreed. |
| US-06 | Removing a photo does not test deletion of the current cover. | Remove the chosen cover and verify replacement behavior or clear validation. |
| US-07 | Zero featured items are untested. | Remove or withdraw the final selected work and verify a usable homepage. |
| US-08 | Available, sold and display-only states are covered, but reserved originals are missing. | Test every accepted availability state and independent print eligibility. |
| US-09 | Fresh direct links are tested after reservation. | Include previously opened pages, featured items and the agreed status propagation interval. |
| US-10 | The garment-specific distinction is classified as Should. | Require correct inquiry behavior whenever garments are publicly offered. |
| NFR-01 | Two observed tasks are insufficient to demonstrate independent maintenance. | Record completion and assistance for the full critical editorial workflow. |
| NFR-04 | “Appropriately sized” cannot produce consistent pass/fail decisions. | Establish explicit image and loading budgets after measuring realistic content. |
| NFR-07 | Recording ownership does not demonstrate recoverability. | Verify account recovery, a sample content restoration and access to an export. |

## Recommended verification record

The current review record is useful, but a slightly more structured record would improve traceability.

| Field | Example |
|---|---|
| Requirement | FR-10 |
| Story | US-07 |
| Scenario | Withdraw the last featured work |
| Environment | Phone, Icelandic, signed-out visitor |
| Expected result | Homepage remains usable without an automatically featured replacement |
| Actual result | Pending |
| Status | Pending |
| Evidence | Screenshot or observation |
| Assistance required | Pending |
| Tested by | Eva or developer |

This should remain lightweight. A separate test management system would be excessive at this stage.

---

# 8. Cross-document inconsistencies

The documents do not contain a fundamental disagreement about the product. Most inconsistencies arise when design proposals become acceptance criteria without an explicit decision.

| Area | Documents | Inconsistency | Recommended resolution |
|---|---|---|---|
| Homepage independence | AGENTS.md, brief, FR-01, FR-10, US-06 | Automatically populated categories may change the homepage. | Define homepage invariants explicitly. |
| Shared data | AGENTS.md, REQUIREMENTS.md | Shared identity and availability are mandatory in AGENTS.md but presented as trial proposals in the requirements. | Promote the shared-data principle to a confirmed business rule. |
| Inquiry status | AGENTS.md, FR-12, US-03 | The invariant applies to all inquiries, while FR-12 primarily describes flash. | State the rule globally and test every applicable work type. |
| Clothing inquiries | FR-04, FR-15, US-10 | General commission distinction is Must, garment-specific distinction is Should. | Make correct behavior mandatory when a garment is offered. |
| Event discovery | Brief, FR-06, FR-14, US-04 | Event discovery is a launch priority, but the homepage announcement is optional. | Require event discoverability independently of the banner. |
| Homepage launch mix | PLAN.md, requirements, US-07 | Both practices are required at launch, but there is no explicit launch acceptance check. | Add a launch content checklist. |
| First-trial fixture | US-06, US-07 | The painting is withdrawn and restored before curation, and restoring is assumed without an explicit functional requirement. | Define restoration or reorganize the test sequence. |
| Contact delivery | Brief, PLAN.md, US-03 | A simulated draft verifies intent but cannot verify production communication. | Separate prototype acceptance from live release acceptance. |
| Editorial testing | Brief, PLAN.md, NFR-01 | The brief asks whether Eva can correct mistakes independently, while the plan explicitly observes only adding and reserving. | Include correction and recovery in Eva's observed trial. |
| Publication privacy | Brief, NFR-06 | An illustrative public storage option may not satisfy draft confidentiality. | Establish protection requirements as feasibility criteria. |

### One apparent inconsistency that is acceptable

The initial trial uses a completed tattoo and an available flash design as its featured selection.

This differs from the intended mixed painting-and-tattoo launch homepage. US-01's fixture documentation explicitly explains that distinction.

I would retain the fixture because it provides a useful test of publishing and subsequently featuring the first painting.

---

# 9. Recommended business-rule consolidation

The requirements would benefit from a short, explicitly numbered business-rule section.

The following are proposed formulations for review.

| Proposed ID | Business rule | Status |
|---|---|---|
| BR-01 | Each artwork has one identity shared between Icelandic and English. | Confirmed constraint |
| BR-02 | Images, prices, dimensions and availability are shared across translations. | Confirmed constraint |
| BR-03 | Publishing work does not automatically feature it on the homepage. | Confirmed constraint |
| BR-04 | Removing a homepage feature does not withdraw the underlying work. | Established requirement |
| BR-05 | A visitor inquiry never reserves, sells or otherwise changes an item. | Confirmed constraint |
| BR-06 | Eva personally confirms reservations and tattoo arrangements. | Confirmed constraint |
| BR-07 | A completed unique tattoo design cannot be requested again as the same design. | Established requirement |
| BR-08 | Availability of an original and eligibility for prints are independent. | Established requirement |
| BR-09 | Publication status and commercial availability are independent. | Established requirement |
| BR-10 | Missing optional prices do not produce zero values or empty price labels. | Established requirement |
| BR-11 | An exhibition may be announced without confirmed dates or venue. | Established requirement |
| BR-12 | Updating published event details preserves its shared address. | Established requirement |
| BR-13 | Missing translations follow an explicitly approved publication policy. | Decision pending |
| BR-14 | Unavailable unique items cannot initiate an exact-item request through the website. | Proposed for confirmation |
| BR-15 | Public content must be approved for publication. | Established constraint |

This would reduce the risk of implementing slightly different interpretations of the same rule across individual stories.

---

# 10. Scope and unnecessary complexity

The MVP is currently disciplined. I would avoid expanding it unnecessarily during Phase 1.

## Preserve as core scope

- Bilingual portfolio.
- Painting and tattoo discovery.
- Individual work pages.
- Mobile-first content management.
- Independent homepage curation.
- Manual availability management.
- Work-specific inquiries.
- General contact.
- Exhibition announcements and stable links.
- Ownership and maintainable handoff.

## Treat as conditional scope

| Capability | Recommendation |
|---|---|
| Clothing and jewelry | Support as content becomes available. Avoid building empty public sections. |
| Automatic rotation | Validate visually before committing. |
| Print inquiries | Include when Eva has works she actually intends to offer as prints. |
| Past exhibition archive | Keep the distinction between past and upcoming events. Defer elaborate archive presentation. |
| Custom category creation | Require only if Eva has a concrete independent editing need. |
| Website inquiry form | Require only if external contact methods prove insufficient. |
| QR code generation | Defer while preserving stable URLs. |
| Automatic event transitions | Evaluate against a simple manual workflow. |

## Continue excluding from the MVP

- Shopping cart and checkout.
- Online payments.
- Automated appointment booking.
- Calendar synchronization.
- Customer accounts.
- Deposits.
- Shipping management.
- Order management.
- Customer relationship management.
- Automated reservation expiry.
- Complex inventory management.

**A contact request does not require a booking system. A sold artwork does not require an e-commerce system.**

The existing portfolio and inquiry model can accommodate both through clear availability rules and manual confirmation.

---

# 11. Recommended technical feasibility evaluation

PLAN.md proposes comparing at most two editing approaches. I agree with that limit.

The comparison should be based on demonstrated capabilities and Eva's observed experience.

## Mandatory feasibility criteria

| Evaluation area | Evidence required |
|---|---|
| Phone editing | Eva independently completes the critical editorial workflow. |
| Bilingual content | One shared work with localized text and shared commercial information. |
| Homepage curation | Independent selection, ordering and safe withdrawal. |
| Media | Practical phone upload, image orientation, cover selection and removal. |
| Availability | One edit updates all relevant public views and languages. |
| Events | Undated publishing, later updates and stable links. |
| Permissions | Appropriate editorial access and protected unpublished content. |
| Recovery | Failed edits and accidental changes can be addressed safely. |
| Ownership | Eva can retain control independently of the original developer. |
| Cost | Realistic recurring expenditure remains within the agreed budget. |
| Portability | Portfolio content and photographs can be obtained for future migration. |

An approach that fails a mandatory condition should not win through a favorable aggregate score.

For example, substantial visual flexibility would not compensate for Eva being unable to publish independently.

## What a visual prototype can establish

- Visual identity and atmosphere.
- Navigation and information hierarchy.
- Typography and Icelandic character support.
- Mobile layout.
- Artwork presentation.
- Homepage composition.
- Inquiry wording and visitor understanding.
- Event announcement presentation.
- Language-switching experience.

## What requires a working technical experiment

- Actual phone uploads.
- Editorial complexity.
- Shared bilingual data.
- Saved changes and persistence.
- Draft privacy and permissions.
- Availability updates.
- Media removal.
- Failed-save recovery.
- Publishing latency.
- Account administration.

A visually convincing simulated editor remains useful for discussion. It cannot establish that the production editing experience is suitable.

---

# 12. Recommended stakeholder questions

I would consolidate the next stakeholder discussion into a small number of practical questions. Eva should not need to make technical architecture decisions.

## Questions for Eva

1. **When you upload a painting, what may change on the homepage automatically, if anything?**

2. **Would you like to publish a work immediately if you have only written its description in one language?**

3. **Is opening an email draft or copying details into Instagram sufficient, or do visitors need to send messages directly from the website?**

4. **What should someone be able to do when a painting is reserved, sold or being saved for an exhibition?**

5. **When you complete a flash tattoo, should the original design remain visible alongside the finished tattoo photograph?**

6. **Would you prefer to add new categories yourself, or would adding work to a small set of existing categories be enough?**

7. **Which editing tasks do you expect to perform most often from your phone?**

8. **What annual cost would you feel comfortable paying to keep the website running?**

9. **Who will write and review Icelandic and English content?**

10. **When is the earliest date that an exhibition invitation or announcement might need a working website link?**

## Questions for Lovisa

- How much ongoing technical support is realistic after launch?
- Who handles renewals, recovery, backups and updates?
- Must Eva have restricted editorial permissions?
- Which unpublished materials must remain confidential?
- What level of dependence on an external service is acceptable?

The remaining visual preferences can be explored more effectively through prototypes.

---

# 13. Recommended Phase 1 completion criteria

The following would provide a practical exit condition for requirements engineering.

| Completion criterion | Current status |
|---|---|
| Product vision documented | ✅ Satisfied |
| Primary audiences identified | ✅ Satisfied |
| Core visitor journeys documented | ✅ Substantially satisfied |
| MVP exclusions documented | ✅ Satisfied |
| Functional requirements identified | ✅ Substantially satisfied |
| Requirement-to-story traceability | 🟡 Partial |
| Availability and inquiry rules agreed | 🟡 Partial |
| Bilingual publication policy agreed | ⬜ Pending |
| Homepage independence fully defined | 🟡 Partial |
| Mobile editing acceptance criteria complete | 🟡 Partial |
| Privacy and editorial access boundaries agreed | 🟡 Partial |
| Operational budget and ownership agreed | ⬜ Pending |
| Accessibility baseline established | 🟡 Partial |
| Technical feasibility criteria established | 🟡 Partial |
| Real editorial workflow validated by Eva | ⬜ Pending — planned trial |
| Earliest publicity deadline confirmed | ⬜ Pending |

The final two items should remain visible as project dependencies. Neither prevents beginning visual exploration.

---

# 14. Final readiness assessment

| Activity | Recommendation |
|---|---|
| Continue requirements engineering | 🟢 Proceed |
| Begin information architecture exploration | 🟢 Proceed |
| Begin visual prototyping | 🟢 Proceed |
| Explore bilingual layouts | 🟢 Proceed |
| Conduct reversible technical feasibility experiments | 🟢 Proceed |
| Trial a real editor with Eva | 🟢 Proceed after defining the trial |
| Commit to production architecture | 🟡 Resolve critical decisions first |
| Begin full application implementation | 🔴 Premature |
| Purchase production services | 🔴 Premature |
| Declare Phase 1 complete | 🟡 Further clarification required |

## Overall conclusion

**The project is sufficiently defined to proceed to visual prototyping and technical feasibility evaluation.**

The existing documentation establishes a clear purpose, reasonable release boundaries and useful initial acceptance scenarios. There is no justification for restarting discovery or substantially expanding the MVP.

I would retain the current milestone in [PLAN.md](PLAN.md):

> Verify that Eva can manage the bilingual portfolio from her phone.

I would strengthen the milestone by requiring Eva to demonstrate that she can correct mistakes, manage homepage curation and update exhibition information independently, alongside publishing work and reserving flash.

The most consequential architectural decision should ultimately be informed by that evidence.

A website that looks exceptional but requires Lovisa to make routine content changes would fail one of the project's most important requirements. The current plan is well positioned to discover that problem early.

**My recommendation is to proceed with a limited prototype while keeping production architecture open and resolving the ten architecture-related findings before committing to a solution.**