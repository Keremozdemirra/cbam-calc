# Backlog

Working queue. The next unchecked item is the one being built. An item stays
unchecked and picks up a `status:` note if it spans more than one working
session — finishing something half-built takes priority over starting the next
one.

Rules of thumb applied to every item:

- one job per tool, done properly, rather than a suite of half-features
- standard library unless a dependency earns its place
- tests that assert a real property, not that the code ran
- a README that says what the tool is *not* for
- any published factor, threshold or rate gets a citation and a vintage

---

## Done

_nothing yet_

## Queue

- [ ] **001 — embedded-emissions** · Direct and indirect embedded emissions per tonne of a CBAM good from installation-level activity data, with the actual-values and default-values routes side by side.
- [ ] **002 — certificate-cost** · Certificates required and their cost under a given ETS price path, applying the free allocation phase-out factor for the relevant year.
- [ ] **003 — origin-carbon-price** · Deduction for a carbon price already paid in the country of origin, including currency conversion and the evidence a claim requires.
- [ ] **004 — goods-scope** · Screen a CN code against the CBAM goods scope and map it to its aggregated goods category.
- [ ] **005 — precursor-chain** · Carry embedded emissions of precursors through into complex goods without double counting a shared input.
- [ ] **006 — supplier-pack** · Generate the data request an EU importer sends to a non-EU installation, and validate what comes back.
- [ ] **007 — quarterly-report** · Assemble the quarterly CBAM report structure from a transaction ledger, flagging incomplete records before submission.
- [ ] **008 — cost-passthrough** · What the certificate bill does to landed cost and gross margin per product line.
- [ ] **009 — bill-sensitivity** · How the bill moves with the ETS price, with actual versus default values, and across the free allocation schedule.
- [ ] **010 — installation-registry** · Track installations, their verified emission figures, the verifier, and the vintage of each number.
