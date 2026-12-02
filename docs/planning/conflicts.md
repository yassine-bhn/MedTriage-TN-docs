# Known conflicts `[[MedTriage-TN MOC]]` (recorded, not silently resolved; `01-decisions` wins)
1. **Backend:** `med.md` **Flask** vs **Django** user correction → **Django 5.x+DRF** (`[[01-decisions]] §2`, ADR-0001, CH1); med.md **not edited**. 
2. **Imaging:** `med.md` **chest X-ray v1 + TorchXRayVision + NIH ChestX-ray14 + sprint-1-xray-model** vs `[[datasets]]/[[models]]` **brain MRI primary; NIH out-of-scope; multi-modal 3D out; `imaging` fixed** vs **med↔registers** + `01-decisions` authority + **NEG-05** → **`blocked` `needs-human`** ADR-0002; S1 target-agnostic; nothing verified. 
3. **med↔registers** `01-decisions` missing; registers `DEFAULT`; `01-decisions` **wins**; created. 
4. **DATASETS/MODELS naming** `DATASETS.md`/`MODELS.md` vs `vision/datasets.md`+`vision/models.md`; canonical = vision; **not duplicated**; steward QA; vision unchanged. 
5. **Sprint file naming** `sprint-1-xray-model.md` name vs target; original sprints missing; reconstructed. 
6. **RAD-DINO** research-only vs MIT conflict; reference-only; no derivative redistribution; `blocked` if unclear. **TorchXRayVision chest-specific not P0 brain;** not used in P0 per `models.md`. **DDXPlus not stomach pain.** 
