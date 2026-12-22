# Eva Rós / bitesoap — working plan

**Current milestone** — Verify that Eva can manage the bilingual portfolio from her phone.  
**Status** — Proposed. No stack selected. No implementation started.  
**Source** — [Discovery brief](docs/Eva_Ros_Website_Brief.md). The public site is targeted for late 2027, before the first promotion needing a link.

## 1. Define the prototype

**Review outcome, 22 December 2026.** Explore the public design now. Keep the production architecture open. [Requirements](docs/REQUIREMENTS.md) distinguish project constraints from trial choices. [Stories](docs/USER_STORIES.md) separate developer checks from Eva’s own trial.

**First design comparison.** Use identical fictional works, navigation and event text for two phone layouts. A uses a rotating selection with controls. B uses a still image with selected works below. Check both languages, long titles, a tattoo-heavy gallery, portrait and landscape images, and the empty selection. Ask Eva which feels like her work and whether a visitor can find the event and contact her. Keep the header visible. Use no live messaging.

**Editor comparison.** Use one candidate first. Try a second if the first leaves a material question unanswered. Record actual limitations, account roles, export options, recurring costs at expected usage and maintenance effort. A polished mockup cannot establish independent editing.

- [ ] Review the trial assumptions in the decision log with Lovisa. Record any changes before testing.
- [ ] Compare at most two viable editing approaches. Consider phone uploads, bilingual fields, the controls Eva sees, cost, access roles and ongoing maintenance.
- [ ] Propose the smallest reversible experiment. Identify what a mockup can demonstrate and what requires a real editor. Record the proposed tools, trade-offs and test steps below.

**Review point** — Lovisa chooses an approach to trial. This choice can change after Eva tests it.

## 2. Test one complete workflow

Use a sample painting, completed tattoo, available flash design and provisional exhibition. Use test content and local previews. Keep live messages and public deployment out of the trial.

| Test | Expected result |
|---|---|
| Add a painting from a phone | The painting appears in its category. The stable Work link leads to the new category. Homepage selections, cards and covers stay unchanged. |
| Feature it, reorder it and remove it from the homepage | No duplicate uploads. The painting stays in the portfolio. |
| Switch IS / EN on a design | The same work stays open. Each language shows the same availability. |
| Open a flash inquiry | The draft identifies the work. Availability stays unchanged. |
| Reserve and release flash as Eva | One edit updates both languages. Reserved work cannot be requested again. |
| Announce a show, then add a date | No invented dates. The original event link still works. |

- [ ] Check visitor-facing behavior on mobile and desktop. Record automated checks and limitations separately.
- [ ] Observe Eva on her phone without coaching. Include cover replacement, a failed edit and retry, curation, reservation and release, event updates and withdrawal. Record assistance and repeat affected tasks after fixes.
- [ ] Decide whether to keep, simplify or replace the editing approach. A simulated editor leaves the real CMS test open.

## 3. After the trial

Before committing to a production approach, verify phone usability, bilingual editing, publication boundaries, recovery and export with a real editor. Compare total cost against an agreed ceiling. Document unsupported cases and resolve any decision that could invalidate the chosen approach. Leave untested criteria pending.

Refine the homepage with Eva, choose the production stack and turn the remaining scope into small, testable tasks. Set the release date against the first invitation or announcement. Defer checkout, automated scheduling and customer accounts.

## Decision log

| Decision | Status | Reason or evidence |
|---|---|---|
| A-01 · Language | Trial only | Hide missing optional descriptions in that language. Confirm essential translations, default language and reviewer. |
| A-02 · Contact | Trial only | Preview an email draft and copyable Instagram details. Ask whether direct submission is necessary. |
| A-03 and A-10 · Sales | Trial only | General questions for exhibition pieces. Confirm advance holds and which offers remain available. |
| A-04 · Flash | Trial only | Mark a drawing completed without publishing a client photo. Ask whether both need separate public pages. |
| A-05 · Home | Trial only | Manual cards and covers. Test first publication and last withdrawal. Confirm the preferred behavior with Eva. |
| A-06 · Media | Required protection | Keep unpublished content private. Confirm whether originals may ever enter the selected service. Test with fictional files. |
| A-07 · Access | Proposed | Eva owns billing and recovery, with a simplified daily editing role. Lovisa has separate technical access. Verify permissions, including whether the editor role is actually restricted. |
| A-08 · Costs | Open | Agree annual ceiling, renewal owner and support if Lovisa is unavailable. No purchases for this experiment. |
| A-09 · Categories | Trial only | Use known categories. Confirm whether Eva needs new types with custom fields herself. |
| Launch | Open | Confirm publicity date, content permissions and a mixed painting and tattoo selection. |

## Later work from the review

- I-01, I-02, I-04 — verify account permissions, permission to publish client photos, removal from managed copies and caches, unnecessary location metadata, backup frequency and sample restoration.
- I-03, I-05, I-07 — agree on availability update delays, preserve shared links and check localized previews after edits.
- I-06, I-08, I-10 — set measurable image budgets after testing representative content, validate publication fields and record browser and device coverage.
- I-09 — test the chosen contact method before launch with an authorized destination. An unsent draft proves no delivery.
- F-01 through F-05 — leave advanced search, exhibition catalogs, built-in QR generation, enhanced revision history and commission switches outside the trial.
