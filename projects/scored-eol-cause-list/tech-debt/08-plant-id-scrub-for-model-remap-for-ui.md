# Tech debt — Plant id scrub for the model, remap for the UI

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-15  
**Logged by:** Elon (draft) · Jonathan lock Option B  
**Status:** Open — **not** a merge blocker for eng E2  
**Choice locked:** Option B (2026-12-15)  
**Ban list (lab / seeds CASE owns):** [03-07-eng-packet-bound-seed-naming.md](../design/03-07-eng-packet-bound-seed-naming.md)  
**Packet cut:** [05-01-build-rank-packet-from-a-spike.md](../design/05-01-build-rank-packet-from-a-spike.md) · [issue 05](../issues/05-case-builds-the-rank-packet-from-a-spike.md)  
**Cite gate (later):** E4 · [tech note 07](../tech-notes/07-cite-or-drop-model-reply.md)  
**Related (lab ids CASE owns):** [05-systematic-lab-equipment-id-rename.md](05-systematic-lab-equipment-id-rename.md)

## Debt

CASE does not own plant names for work orders, stations, racks, or fixtures. MES can store ids that hold ban words. Example: `EOL-FIXTURE-COLD-123`. The word `COLD` can bias the rented model.

Lab seeds are different. CASE owns those strings. Cut E0 / [03-07](../design/03-07-eng-packet-bound-seed-naming.md) scrub them at the source. That path is not this debt.

When real MES ids enter the packet path, CASE must follow Option B:

1. The model packet must not contain ban words in those id fields.
2. The UI must show the MES id so the field engineer finds the asset.
3. CASE must own the map between the scrubbed packet string and the MES id. The map must round-trip with no drift.

Two views of one id. One store of truth for the MES string. One scrub view for the model only.

## Options (locked)

| Option | Rule | Status |
|---|---|---|
| A | Keep the MES id in the packet. Rely on E4 cite-or-drop after generate. | Rejected |
| B | Scrub ban words for the model packet. Show the MES id on the UI. CASE owns the map. | **Locked** |

## Pay by

**Trigger:** Real MES work-order / station / rack / fixture ids enter the rank packet path (not lab seed-only packs).

1. Design the scrub rule for packet-bound id fields (work order, station, rack, fixture, and any other id that lands in the packet). Ban list starts from [03-07](../design/03-07-eng-packet-bound-seed-naming.md). Expand only with a named plant example.
2. Design where CASE stores the map (request-scoped transform vs durable table). Prefer the thinnest map that still remaps for UI and audit.
3. Packet builder emits scrubbed ids only. UI / cite display remaps to the MES id.
4. Prove round-trip: scrub → show MES id → same asset. Prove no ban word in the model packet id fields. Prove allowlist cause sentences can still hold plant cause names.
5. Keep E4 cite-or-drop. Scrub does not replace the cite gate.

## Close when

- Option B ships on the plant packet path.
- Model packet id fields have no ban substrings.
- UI shows the MES ids the plant uses.
- Map round-trip has automated proof.
- CASE keeps lab seed scrub ([03-07](../design/03-07-eng-packet-bound-seed-naming.md) · debt 05) as a separate path that CASE owns at the source.

## Not this debt

- Eng E2 builder on lab / scrubbed seeds (issue 05 / design 05-01).
- Renaming lab equipment ids CASE owns ([05](05-systematic-lab-equipment-id-rename.md)).
- Changing MES naming policy on the plant (MES / management owns that).
- Building E4 cite-or-drop (E4 ticket).
- Inventing RH or rewriting humidity lines.
