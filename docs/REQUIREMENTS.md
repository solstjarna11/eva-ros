# Eva Rós / bitesoap — requirements

**Phase 1 · Draft for review · 22 December 2026**

[Discovery brief](Eva_Ros_Website_Brief.md) · [User stories and acceptance tests](USER_STORIES.md) · [Working plan](../PLAN.md)

## Release goal

Help collectors, galleries and clients discover Eva under either name, explore her work, ask about a particular piece and find her next exhibition. Eva should be able to keep the site current from her phone. Target late 2027, with the first usable public link ready before invitations or publicity need it. Confirm that earlier date with Eva.

**Scope guide.** The tables preserve the IDs from the initial discussion. “Must” is the proposed launch baseline. “Should” is the next priority if time and content permit. “Could” is optional. These priorities and the detailed tests are a working interpretation for review. No platform, domain or publication date has been selected.

## Functional scope

| ID | Priority | Expected behavior | Story |
|---|---|---|---|
| FR-01 | Must | Browse published work by category. Start with tattoos and paintings. Enable clothing and jewelry when content is ready. New types with custom fields remain open. | US-01 |
| FR-02 | Must | Open a shareable page for one work with its full image, identifying title or reference and relevant details. | US-02 |
| FR-03 | Must | Add and view one or more photos per work, with a chosen cover. | US-02 |
| FR-04 | Must | Start an inquiry from a work and carry its identity into the message. Where both are offered, distinguish a unique piece from a commission. No inquiry changes availability. | US-03, US-10 |
| FR-05 | Must | Offer email and Instagram contact, including a general contact route for gallery invitations. Eva confirms dates and requests personally. | US-03 |
| FR-06 | Must | Make events discoverable from navigation even without a banner. Allow incomplete dates and venue. Add dates, venue and visiting information later at the same address. | US-04 |
| FR-07 | Must | Offer Icelandic and English through a visible header control. Keep the current work, event or category selected when switching languages. | US-05, US-16 |
| FR-08 | Must | Eva can create, preview, publish, correct and withdraw work and events. Keep drafts out of the public site. | US-06, US-14, US-16 |
| FR-09 | Must | Eva can complete routine updates on her phone and can also edit from a laptop. | US-06, US-14 |
| FR-10 | Must | Eva controls the homepage selection and order independently of publication date. New work starts with homepage featuring off. | US-07 |
| FR-11 | Must | Display applicable availability and optional prices. Allow the availability of prints to differ from that of the original. | US-08, US-15 |
| FR-12 | Must | Eva can reserve, release and mark a unique flash design completed. Sending an inquiry never creates a reservation. | US-09 |
| FR-13 | Should | Rotate selected opening images, with previous, next and pause controls and a usable single-image display. | US-07 |
| FR-14 | Should | Eva can activate or retire a static event announcement independently of the event page. | US-04 |
| FR-15 | Should | Offer custom work on a client’s garment. If offered, FR-04 requires distinct inquiry wording. | US-10 |
| FR-16 | Should | Offer a print inquiry for works Eva marks as eligible. | US-08 |
| FR-17 | Should | Keep selected past exhibitions accessible without listing them as upcoming. | US-04 |
| FR-18 | Could | Provide QR codes for a stable event or work URL if Eva and the venue want them. | US-11 |
| FR-19 | Deferred | Online checkout, payments, customer accounts, shipping and order management. | Outside release |
| FR-20 | Deferred | Automated tattoo scheduling, calendar availability, deposits and booking confirmations. | Outside release |

## Rules and review decisions

**From Eva.** The homepage starts with both painting and tattoo work. Its emphasis can change. Original tattoos and garments are one of a kind. Completed tattoos can inspire new custom requests. Eva decides individually how to handle client-supplied motifs. Original paintings are initially intended for sale at the exhibition. Prices remain optional.

### Project constraints

- **BR-01 and BR-02** — Maintain one work identity, image set, order, price, currency, dimensions and availability across languages. Descriptions and labels can differ.
- **BR-03 and BR-04** — Publication never automatically features a work. Removing a feature leaves its underlying record published.
- **BR-05, BR-06 and BR-07** — Only Eva confirms a request. Starting, sending or abandoning an inquiry changes no state. Completed original designs cannot be requested again.
- **BR-08, BR-09 and BR-10** — Publication, original availability and print eligibility are independent. Omit missing prices. Selling an original alone never removes it from the portfolio.
- **BR-11 and BR-12** — Undated events are allowed. Their public links survive edits.
- **BR-15** — Publish approved material only. Keep confidential materials out of the trial.

### Trial assumptions for Eva to review

**BR-13 · Missing translations.** Share an original title or reference. Omit missing optional descriptions without switching languages. Provide localized navigation, actions, statuses, essential visiting instructions and meaningful image alternatives. Test incomplete optional text. Decide how incomplete essential translations affect publication before release.

**Homepage.** A permanent Work link opens the catalog. Publishing the first painting adds it to that catalog. Eva selects homepage cards and covers separately. On withdrawal, hide invalid selections, including empty categories. Never choose replacement art automatically. With no featured works, retain the artist introduction, Work link, events and contact.

**BR-14 · Trial availability matrix.** General contact remains available for every state. Exact-item inquiry means asking about that specific piece. A visitor cannot place a hold.

| Published work | Exact-item inquiry | Other actions |
|---|---|---|
| Available original, garment or jewelry | Yes | Print or commission only when offered |
| Reserved, sold or display-only original, garment or jewelry | No | Independent print or custom offer if enabled |
| Painting held for exhibition | No, use display only | Show event information and allow general questions |
| Available flash | Yes | New custom inquiry |
| Reserved flash or completed tattoo | No | Separate new custom inquiry if offered |

**Completion.** Test a completed drawing with the same reference and no client photo. Allow an approved photo later. Confirm independent publication needs before fixing the data model.

**Publication.** Drafts can be incomplete. For trial publication, require a distinct reference, category, approved cover with text alternative and applicable status. Support optional medium and dimensions for paintings, placement and size for flash, and size or material for clothing and jewelry. Validate any supplied currency and price. Events need a title or announcement. Validate dates when both are supplied. Show postponed or cancelled states explicitly. Retire stale promotions and keep ended events out of upcoming listings.

## Quality targets for review

These are suggested verification checks. Record results with the relevant stories in [USER_STORIES.md](USER_STORIES.md).

| ID | Goal | How to verify |
|---|---|---|
| NFR-01 | Independent editing | Observe publication, curation, correction, error recovery, reservation, release, event updates and withdrawal on Eva’s phone. Record help needed per task. |
| NFR-02 | Responsive layout and readability | Check portrait phone and desktop widths in both languages. No clipped labels, horizontal page scrolling or content hidden by the persistent header. Check “Húðflúr”, “Viðburðir” and “Eva Rós”. |
| NFR-03 | Accessible browsing | Proposed target is WCAG 2.2 AA. Check text and control contrast, touch targets, keyboard operation and dismissal, visible focus, page language, text resizing, image alternatives and text status labels. Respect reduced motion. Prototype checks alone cannot establish conformance. |
| NFR-04 | Image quality and loading | At phone size, inspect image requests for appropriately sized previews. Do not download every full-resolution original to open a gallery. Show the complete uncropped work on its detail page. |
| NFR-05 | Identity and sharing | Include Eva Rós and bitesoap in the introduction and homepage title. Verify shared work and event links open directly without sign-in. Search ranking is outside this acceptance test. |
| NFR-06 | Publishing boundaries | Test with fictional data. Check signed-out and role-specific access to drafts, previews, editing, data responses and direct unpublished file URLs. Record exposed draft assets as a failed check. For previously public media, verify removal from managed locations separately from third-party copies. Use approved web copies. Keep client correspondence and embargoed originals outside public storage and Git. |
| NFR-07 | Maintainability and handoff | Demonstrate an edit without source changes, document account ownership and recovery, and record recurring costs and responsibility for renewals before launch. |

**Visual review.** Use Fischersund as the main reference for light, image scale, category cards and navigation. Explore Werwulf-inspired lettering with readable Icelandic characters. Keep the header visible. Avoid scrolling promotion tickers and forced narrative scrolling. Let Eva judge the balance of dark fantasy, elegance and clarity using her selected imagery.

## Open decisions

| Decision | Safe assumption for the first trial | Resolve by |
|---|---|---|
| Which editing approach should we test first? | Compare at most two against US-06, US-07 and US-09. Separate editor capabilities from a mockup. | Before implementing the editor trial |
| How should the two names appear? | Use Eva Rós and bitesoap together. Treat @bite_soap as the social handle. | Visual review |
| Who translates and what happens if a translation is missing? | Include a missing optional description. Test BR-13. Default language remains open. | Before architecture commitment |
| Should inquiries open a draft or submit a form? | Preview an unsent draft. Use fictional contacts. | Before architecture commitment |
| Which images, prices and sold works can appear? | Use fictional sample records and approved placeholders. | Before real content entry |
| What is the budget and who owns the accounts? | Compare costs without purchasing services or selecting a vendor. | Before architecture commitment |
| When does promotion start and who handles exhibition sales? | Use an undated announcement. Keep QR codes optional. | Before promotion or printing |
