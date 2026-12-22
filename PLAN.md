# Eva Rós / bitesoap — working plan

**Current milestone** — Verify that Eva can manage the bilingual portfolio from her phone.  
**Status** — Proposed. No stack selected. No implementation started.  
**Source** — [Discovery brief](docs/Eva_Ros_Website_Brief.md). The public site is targeted for late 2027, before the first promotion needing a link.

## 1. Define the prototype

- [ ] Separate confirmed requirements from design proposals and unknowns. Flag only decisions that prevent this trial.
- [ ] Compare at most two viable editing approaches. Consider phone uploads, bilingual fields, the controls Eva sees, cost, access roles and ongoing maintenance.
- [ ] Propose the smallest reversible experiment. Identify what a mockup can demonstrate and what requires a real editor. Record the proposed tools, trade-offs and test steps below.

**Review point** — Lovisa chooses an approach to trial. This choice can change after Eva tests it.

## 2. Test one complete workflow

Use a sample painting, completed tattoo, available flash design and provisional exhibition. Use test content and local previews. Keep live messages and public deployment out of the trial.

| Test | Expected result |
|---|---|
| Add a painting from a phone | The painting appears in its category. The existing homepage stays unchanged. |
| Feature it, reorder it and remove it from the homepage | No duplicate uploads. The painting stays in the portfolio. |
| Switch IS / EN on a design | The same work stays open. Each language shows the same availability. |
| Open a flash inquiry | The draft identifies the work. Availability stays unchanged. |
| Reserve and release flash as Eva | One edit updates both languages. Reserved work cannot be requested again. |
| Announce a show, then add a date | No invented dates. The original event link still works. |

- [ ] Check visitor-facing behavior on mobile and desktop. Record automated checks and limitations separately.
- [ ] Have Eva try adding a painting and reserving flash on her own phone without coaching. Record where she gets stuck.
- [ ] Decide whether to keep, simplify or replace the editing approach. A simulated editor leaves the real CMS test open.

## 3. After the trial

Refine the homepage with Eva, choose the production stack and turn the remaining scope into small, testable tasks. Set the release date against the first invitation or announcement. Defer checkout, automated scheduling and customer accounts.

## Decision log

| Decision | Status | Reason or evidence |
|---|---|---|
| Editor and CMS | Open | Await phone trial |
| Homepage emphasis | Mixed at launch | Eva wants to adjust it as her portfolio evolves |
| First language and missing translations | Open | Trial with both languages populated |
| Inquiry delivery | Open | Simulate a draft for the trial |
