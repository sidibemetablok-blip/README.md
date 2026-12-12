## Module `V1-grav` — Embedded Victim Trigger and Physical Profile

### Purpose
`V1-grav` combines two functions under a single identifier, housed inside a sealed enclosure embedded directly in the floor (slab or technical flooring) on a **10-year renewable contract cycle**:
1. **Victim-initiated activation**: local utterance of an agreed codeword (default reference: "Axiome", customizable in French or Bambara to avoid detection), captured via local acoustic/vibrational conduction.
2. **Fallback physical qualification**: when the face is masked or out of frame, the module reads mechanical waves transmitted through the floor (gravity, weight distribution, gait cadence) and pairs them with weapon sensors (`V1`, `V2a`, `V2b`) linked to `ID_Sortie`.

### Power Supply and Lifecycle (10-Year Renewable)
- **Mechanical autonomy**: piezoelectric energy harvesting from footstep pressure, with no power cable run from the building's electrical panel.
- **Ten-year milestone**: 10-year renewable operating contract; at each term, scheduled opening of the inspection hatch for seal inspection, energy reserve check, and renewal.
- **Non-renewal clause (open to public / partner decision)**: the technical protocol does not predetermine the fate of unopened `LOCAL_SEALED` records at the end of a cycle. Two options are left to public deliberation and contracting partner choice:
  - *Option A — Sealed handover*: physical transfer to an authorized judicial authority (court registry or archives) prior to dismantling the enclosure.
  - *Option B — Irreversible erasure*: on-site cryptographic and hardware destruction during decommissioning.

### Execution Flow (Local Sealed Storage, 100% Offline)
1. **Offline standby**: acoustic and vibrational detection runs strictly locally inside the embedded enclosure (zero network dependency, no audio stream transmitted).
2. **Activation (`STATE_ACTIVE`)**: the codeword triggers capture of a short timestamped buffer (15 to 30 seconds) and reads `V1-grav` parameters transmitted through the floor.
3. **Local sealing (`LOCAL_SEALED`)**: the buffer and incident report (timestamp, fixed anchor reference, `V1-grav` vector, `ID_Sortie` status) are encrypted and stored **exclusively in the enclosure's internal memory**, paired with an internal cryptographic hash. No trace or hash is sent to any external registry.
4. **Controlled opening (physical access)**: dossier extraction and decryption occur only after mechanical opening of the sealed hatch and direct wired connection by an authorized judge or designated trusted third party (dual authorization or escrowed key), with access logging.

### Safeguards (Privacy-by-Design & Sovereignty)
- Zero wireless dependency: no radio interface is used during activation or extraction.
- Weight and gait alone never constitute definitive proof of identity: they serve solely as correlation indicators in fallback mode (`V1-grav`).
- No autonomous physical action: the module is strictly limited to qualification, local sealing in the memory log, and availability under warrant or trusted third party.
