# Eva Rós / bitesoap — requirements

**Phase 1 · Draft for review · 22 December 2026**

[Discovery brief](Eva_Ros_Website_Brief.md) · [User stories and acceptance tests](USER_STORIES.md) · [Working plan](../PLAN.md)

## Release goal

Help collectors, galleries and clients discover Eva under either name, explore her work, ask about a particular piece and find her next exhibition. Eva should be able to keep the site current from her phone. Target late 2027, with the first usable public link ready before invitations or publicity need it. Confirm that earlier date with Eva.

**Scope guide.** The tables preserve the IDs from the initial discussion. “Must” is the proposed launch baseline. “Should” is the next priority if time and content permit. “Could” is optional. These priorities and the detailed tests are a working interpretation for review. No platform, domain or publication date has been selected.

## Functional scope

| ID | Priority | Expected behavior | Story |
|---|---|---|---|
| FR-01 | Must | Browse published work by category. Start with tattoos and paintings. Support clothing, jewelry and future categories as material becomes available. | US-01 |
| FR-02 | Must | Open a shareable page for one work with its full image, identifying title or reference and relevant details. | US-02 |
| FR-03 | Must | Add and view one or more photos per work, with a chosen cover. | US-02 |
| FR-04 | Must | Start an inquiry from a work and carry its identity into the message. Distinguish requests for a unique piece from commissions. | US-03 |
| FR-05 | Must | Offer email and Instagram contact, including a general contact route for gallery invitations. Eva confirms dates and requests personally. | US-03 |
| FR-06 | Must | Publish an event before all details are known. Add dates, venue and visiting information later at the same address. | US-04 |
| FR-07 | Must | Offer Icelandic and English through a visible header control. Keep the current work, event or category selected when switching languages. | US-05 |
| FR-08 | Must | Eva can create, preview, publish, correct and withdraw work and events. Keep drafts out of the public site. | US-06 |
| FR-09 | Must | Eva can complete routine updates on her phone and can also edit from a laptop. | US-06 |
| FR-10 | Must | Eva controls the homepage selection and order independently of publication date. New work starts with homepage featuring off. | US-07 |
| FR-11 | Must | Display applicable availability and optional prices. Allow the availability of prints to differ from that of the original. | US-08 |
| FR-12 | Must | Eva can reserve, release and mark a unique flash design completed. Sending an inquiry never creates a reservation. | US-09 |
| FR-13 | Should | Rotate selected opening images, with previous, next and pause controls and a usable single-image display. | US-07 |
| FR-14 | Should | Eva can activate or retire a static event announcement independently of the event page. | US-04 |
| FR-15 | Should | Distinguish buying an existing hand-painted garment from requesting a custom piece on a client’s garment. | US-10 |
| FR-16 | Should | Offer a print inquiry for works Eva marks as eligible. | US-08 |
| FR-17 | Should | Keep selected past exhibitions accessible without listing them as upcoming. | US-04 |
| FR-18 | Could | Provide QR codes for a stable event or work URL if Eva and the venue want them. | US-11 |
| FR-19 | Deferred | Online checkout, payments, customer accounts, shipping and order management. | Outside release |
| FR-20 | Deferred | Automated tattoo scheduling, calendar availability, deposits and booking confirmations. | Outside release |

## Rules and review decisions

**From Eva.** The homepage starts with both painting and tattoo work. Its emphasis can change. Original tattoos and garments are one of a kind. Completed tattoos can inspire new custom requests. Eva decides individually how to handle client-supplied motifs. Original paintings are initially intended for sale at the exhibition. Prices remain optional.

**Proposed for the trial.** Keep one shared identity, image set, price and status per work. Localize titles, captions, labels and descriptions as needed. Use a simulated draft with a reference and link. Give Instagram users a copyable reference. Marking a design reserved removes its request action in both languages. A visitor who already has the link can still contact Eva generally.

| Item | Proposed states | Important distinction |
|---|---|---|
| Work or event | Draft, published, withdrawn | Publication controls public visibility. Removing a homepage feature leaves the item published. |
| Flash | Available, reserved, completed | Eva can release a reservation. A completed design is no longer requestable. |
| Painting or garment | Available, reserved, sold, display only | Selling a piece need not remove it from the portfolio. Eva chooses which works remain published. |
| Print eligibility | Offered or off | Independent of whether the original is sold. |
| Event | Upcoming, current, past | Permit an upcoming announcement with unconfirmed dates. Never fabricate dates. |

## Quality targets for review

These are suggested verification checks. Record results with the relevant stories in [USER_STORIES.md](USER_STORIES.md).

| ID | Goal | How to verify |
|---|---|---|
| NFR-01 | Independent editing | Observe Eva publishing a painting and reserving flash without coaching on her own phone. Record any point where help was needed. |
| NFR-02 | Responsive layout and readability | Check portrait phone and desktop widths in both languages. No clipped labels, horizontal page scrolling or content hidden by the persistent header. Check “Húðflúr”, “Viðburðir” and “Eva Rós”. |
| NFR-03 | Accessible browsing | Reach navigation, image controls, language switch and inquiry by keyboard. Check visible focus, meaningful image alternatives and a reduced-motion experience without automatic rotation. |
| NFR-04 | Image quality and loading | At phone size, inspect image requests for appropriately sized previews. Do not download every full-resolution original to open a gallery. Show the complete uncropped work on its detail page. |
| NFR-05 | Identity and sharing | Include Eva Rós and bitesoap in the introduction and homepage title. Verify shared work and event links open directly without sign-in. Search ranking is outside this acceptance test. |
| NFR-06 | Publishing boundaries | Test as a signed-out visitor. No editing actions or unpublished content should be accessible through public pages or data responses. Use approved web copies. Keep client correspondence and embargoed originals outside public storage and Git. |
| NFR-07 | Maintainability and handoff | Demonstrate an edit without source changes, document account ownership and recovery, and record recurring costs and responsibility for renewals before launch. |

**Visual review.** Use Fischersund as the main reference for light, image scale, category cards and navigation. Explore Werwulf-inspired lettering with readable Icelandic characters. Keep the header visible. Avoid scrolling promotion tickers and forced narrative scrolling. Let Eva judge the balance of dark fantasy, elegance and clarity using her selected imagery.

## Open decisions

| Decision | Safe assumption for the first trial | Resolve by |
|---|---|---|
| Which editing approach should we test first? | Compare at most two against US-06, US-07 and US-09. Separate editor capabilities from a mockup. | Before implementing the editor trial |
| How should the two names appear? | Use Eva Rós and bitesoap together. Treat @bite_soap as the social handle. | Visual review |
| Who translates and what happens if a translation is missing? | Use complete bilingual sample records. No default language or fallback assumed. | Before production publishing rules |
| Should inquiries open a draft or submit a form? | Preview an unsent draft. Use fictional contacts. | Before connecting live channels |
| Which images, prices and sold works can appear? | Use fictional sample records and approved placeholders. | Before real content entry |
| What is the budget and who owns the accounts? | Compare costs without purchasing services or selecting a vendor. | Before signup or purchase |
| When does promotion start and who handles exhibition sales? | Use an undated announcement. Keep QR codes optional. | Before promotion or printing |
