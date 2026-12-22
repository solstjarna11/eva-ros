# Eva Rós / bitesoap — user stories and acceptance tests

**Phase 1 · Draft for review · No tests have been executed against a website.**


[Requirements and priorities](REQUIREMENTS.md) · [Working plan](../PLAN.md) · [Discovery brief](Eva_Ros_Website_Brief.md)

## First trial

Start with the smallest useful question. Can Eva publish from her phone, control the homepage and manage a unique design without entering the same information twice?

Use fictional bilingual records. Leave P-01’s optional English description empty at first. Prepare two pictures for a new painting P-01, a published completed tattoo T-01, available flash F-01 and an undated event E-01. Start with T-01 and F-01 featured. This temporary selection is a test fixture. The public launch selection should include painting and tattoo work.

1. Start US-06. Capture the initial homepage. Publish P-01 from Eva’s phone. Check both images in US-02 before removing one. Run US-07, US-14, US-15 and US-16 while it is published. Save withdrawal and destructive edge cases for the end or reset the fictional data between tests.
2. Run US-05, US-03 and US-09 on F-01. Switch language, preview an inquiry without sending it, then reserve and release it as Eva.
3. Run US-04 on E-01. Announce it now and supply fictional test dates only in a later edit.

A mockup can demonstrate layout, copy and navigation. Use an actual editor with saved changes to verify publishing and permissions. Check results in a separate signed-out browser. Record the device, pass or fail, evidence and any help Eva needed. Leave untested checks marked pending.

Review mapping — the proposed artist biography (US-12), general contact (US-13) and exhibition visitor (US-17) checks extend US-01, US-03 and US-04 respectively. The other new stories keep their review IDs.

## Visitor and artist stories

### US-01 · Find the artist and browse by medium

**FR-01 · NFR-02 · NFR-05**

As a visitor who knows only one of Eva’s names, I want to recognize the artist and find the kind of work I came for.

- [ ] A bilingual introduction connects Eva Rós and bitesoap and links to the work. No empty biography sections. Reach every populated category through the persistent Work link, even without a homepage card.
- [ ] Choosing Tattoos separates available flash from completed work. Paintings show in their own category.
- [ ] An unpublished piece stays out of listings. A category with no published content has no dead homepage link.

### US-02 · Inspect and share a work

**FR-02, FR-03 · NFR-03 · NFR-04 · NFR-05**

As a collector, I want to see the complete piece and share the same work with someone else.

- [ ] Open P-01 after publication. Its chosen cover, full composition, additional image and supplied details are accessible. Missing optional fields leave no empty labels.
- [ ] Open a single-image work. It has no useless next or previous controls.
- [ ] Open a copied link in a signed-out browser. It shows the same piece. Change the title, category or translation and revisit the old address. Check keyboard access, dismissal, image descriptions, focus and phone image sizes.

### US-03 · Inquire without committing to a booking

**FR-04, FR-05 · NFR-02 · NFR-03**

As a visitor, I want Eva to know which work I mean and what I am asking for.

- [ ] From F-01, preview an inquiry containing its reference and link in the selected language. Closing the draft leaves the design available and creates no booking.
- [ ] For a custom tattoo, prompts cover the idea, approximate size, body placement and availability. A completed tattoo offers a new custom inquiry without offering the same design again.
- [ ] Find the general email and Instagram options without selecting a work. When an email app is unavailable, the address and work reference can be copied.
- [ ] A gallery visitor can copy the address and find the intended Instagram account from navigation in either language, without tattoo fields.
- [ ] Ask a visitor what happened after opening or copying an inquiry and who confirms the reservation. Show “Open email draft” / “Opna tölvupóstsdrög”. Test “Eva confirms availability. A request does not reserve this design.” / “Flúrmyndin er ekki frátekin fyrr en Eva hefur staðfest það.”
- [ ] Simulate completion and abandonment locally. No availability changes or live messages. Separately verify the approved production contact route before launch.

### US-04 · Announce an exhibition before the date is final

**FR-06 · NFR-05**

As Eva, I want one event link I can share early and update as details are confirmed.

- [ ] Publish E-01 with a short announcement. No invented date, venue, countdown or blank event fields appear.
- [ ] Find E-01 through navigation without a banner. Add dates before hours, then venue, hours and directions. The original link works in both languages.
- [ ] Change dates, postpone, cancel and finish separate sample events. Old dates never appear as confirmed for a postponed show. Cancelled and past shows leave upcoming promotions. Verify zero and multiple upcoming events.
- [ ] **Should · FR-14** — Turn a static homepage announcement on and off. Removing it leaves E-01 published.
- [ ] **Should · FR-17** — Move a finished event into the archive. It leaves the upcoming list and its direct link still works.

### US-05 · Change languages without losing the work

**FR-07 · NFR-02**

As a visitor, I want to change language while staying on the item I am viewing.

- [ ] Switch IS → EN → IS from the header on a category, F-01 and E-01. Each switch retains the same item and changes the corresponding text and controls.
- [ ] Photos, price and availability agree in both languages. Check Icelandic characters and long labels on phone and desktop.
- [ ] Test BR-13 with P-01. Check long headings, localized dates, price format and Icelandic characters including Þ, Ð, Æ and Ö in every proposed font weight.

### US-06 · Publish, correct and withdraw from a phone

**FR-08, FR-09 · NFR-01 · NFR-06 · NFR-07**

As Eva, I want to update the site myself between appointments.

- [ ] On her phone, Eva creates P-01, selects photos, chooses a cover, adds a title and an Icelandic description and previews the draft. A signed-out visitor cannot read the draft.
- [ ] Publish P-01. It appears in Paintings while the featured selection remains unchanged. Refresh the public page to verify the change persisted.
- [ ] Correct a caption. Remove the current cover. Select a replacement or receive a clear prompt before publication. Check on a laptop. Leave a valid cover for later tests.
- [ ] At the end, withdraw P-01 and verify it disappears from listings and its old address no longer shows the work. Correct and withdraw E-01 after its tests. Verify visitors cannot edit records.

### US-07 · Curate the homepage separately

**FR-10 · NFR-01 · NFR-03**

As Eva, I want to shift the emphasis toward painting whenever I choose.

- [ ] Compare the homepage before and after publishing the first painting. No change to cards, covers, announcements or featured order. Paintings is reachable via Work. Feature P-01 from existing work and move it to the front. Check the order after refreshing. No second upload is needed.
- [ ] Remove P-01 from the selection. It remains in Paintings. Withdrawing a featured item removes its public feature and leaves no broken link.
- [ ] In an isolated run withdraw the last featured work and empty a category. No arbitrary replacements, broken cards or empty carousel. Work, events and contact remain reachable.
- [ ] **Should · FR-13** — With multiple images, test manual navigation and pause. With reduced motion, there is no autoplay. With one image, hide unnecessary controls.

### US-08 · Distinguish an original from a print

**FR-11 · NFR-02**

As a buyer, I want to understand what is available and how to ask about it.

- [ ] Show the supplied price and currency on an available work. Removing the price leaves no zero value or empty label.
- [ ] Mark a published original sold. The site no longer offers purchase of that original. A display-only piece makes no promise of sale.
- [ ] **Should · FR-16** — Enable prints for a sold original. The inquiry identifies a print. Disable prints and verify that action disappears in both languages.

### US-09 · Control one-of-a-kind flash

**FR-12 · NFR-01 · NFR-06**

As Eva, I want to confirm each reservation personally and release it if plans change.

- [ ] For an available design, opening an inquiry leaves the status unchanged. A visitor cannot set the status.
- [ ] Eva reserves F-01 once. Check the gallery and detail page in both languages. Test a direct link, featured card and previously open page after refresh. Record time to consistency. Agree an acceptable delay before production. An external draft may still exist.
- [ ] Release F-01. Its request action returns. Mark the design completed and verify it can appear as portfolio work without being offered again.

### US-10 · Request a custom garment

**Should · FR-15 · FR-04 applies whenever these offers coexist**

As a clothing client, I want to distinguish an existing piece from a custom commission.

- [ ] An available garment shows any supplied size, materials and price. Its inquiry identifies that garment.
- [ ] A separate custom inquiry lets the client mention their own garment. When the original sells, the exact item is no longer offered. The custom option can remain available.

### US-11 · Revisit an exhibition work by QR code

**Could · FR-18**

As an exhibition visitor, I want a link I can reopen after leaving the venue.

- [ ] If selected, scan a sample code on a phone and confirm the intended public event or painting opens directly.
- [ ] Edit a description and scan again. The destination remains valid. Test the final domain and printed proof before distributing codes.

### US-14 · Recover from a failed edit

**FR-08, FR-09 · NFR-01 · NFR-07**

As Eva, I want to know what was saved and correct mistakes without calling Lovisa.

- [ ] Try several photos straight from Eva’s phone, including large images, different orientations and her usual file formats. Record conversions or manual preparation needed.
- [ ] Interrupt a test upload or save. Check that the last published version is intact, the failed change is clear and a retry does not duplicate the work.
- [ ] Verify Eva can correct an erroneous publication or reservation. Record what can be recovered after withdrawal and what requires technical assistance.

### US-15 · Change availability once

**FR-11 · NFR-01**

As Eva, I want to change what is offered while keeping the work on display.

- [ ] From a phone, test available, reserved, sold and display-only states against BR-14 in both languages. The feature order and publication state stay unchanged.
- [ ] Verify an independent print or commission offer survives a change to the original when enabled. A visitor cannot change the status.

### US-16 · Add a translation later

**FR-07, FR-08 · NFR-01**

As Eva, I want to manage translations without repeating the same work.

- [ ] The editor identifies a missing optional description. Under the trial rule, English omits it while Icelandic shows it.
- [ ] Add the translation without repeating photo uploads or price entry. The first language, availability and existing links remain intact.

### US-18 · Retain access and recover content

**Before launch · NFR-06 · NFR-07**

As Eva, I want to retain control of the site if support arrangements change.

- [ ] Verify separate accounts, ownership, recovery and actual editing permissions. Record who pays for renewals and who handles backups.
- [ ] Export sample work with both languages and images. Demonstrate a restore in a test environment and record missing data or support needed.

## Review record

For each check record story ID, device, language, expected and observed outcome, tester, assistance and evidence. Use one row per trial. Separate what the developer verified from what Eva completed independently.

| Trial | Status | Evidence to record |
|---|---|---|
| Public pages, both languages | Pending | Device, widths, screenshots and failed checks |
| Real editor and persistence | Pending | Editing approach, actions tried and signed-out results |
| Eva’s phone trial | Pending | Tasks completed, prompts needed and points of confusion |
| Handoff readiness | Pending | Ownership, recovery, recurring costs and maintenance responsibilities |
