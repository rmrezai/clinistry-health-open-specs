# Specification: Clinistry AI Medical Receptionist (Aura Voice MD v11)

- **Canonical Production Endpoint:** [https://www.clinistryhealth.com/ai-receptionist](https://www.clinistryhealth.com/ai-receptionist?utm_source=github&utm_medium=open_specs_doc&utm_campaign=ai_receptionist_v11)
- **24/7 Automated Live Test Telephone Line:** `+1 (910) 983-2572` (`DTMF 5` CPT/LCD pre-check · `DTMF 6` e-fax desk · `DTMF 0` warm staff transfer)
- **Client Embed SDK & Schemas Repository:** [`https://github.com/rmrezai/ai-medical-receptionist`](https://github.com/rmrezai/ai-medical-receptionist)
- **GitHub Pages ROI & Widget Configurator:** [`https://rmrezai.github.io/ai-receptionist/`](https://rmrezai.github.io/ai-receptionist/)

## Core Architectural Invariants (v11)

1. **Zero-PHI Public Web Sandbox vs. Signed HIPAA BAA Dedicated Clinic Lines:** Public web evaluation operates strictly on synthetic state with zero persistent PHI; live forwarded clinic phone lines run under an executed month-to-month HIPAA Business Associate Agreement with zero audio retention and zero model training.
2. **Deterministic §8 Emergency Interruption:** Pre-empts intake on chest pain, stroke signs, severe dyspnea, anaphylaxis, or crisis utterances and directs callers to **911** or **988**.
3. **Unified 5-Consent ESIGN Gate:** Captures `45 CFR § 164.520` HIPAA NPP, Telemedicine + E911 dispatch location, TEFCA/e-Fax ROI, Specialist Auto-Fax, and `45 CFR § 149.610(c)` No Surprises Act Good-Faith Estimate.
4. **EHR SmartPhrase Outputs:** Emits structured `.CLINISTRYFRONT`, `.CLINISTRYAURAINTAKE`, `.CLINISTRYCOVCHECK`, `.CLINISTRYELIGPA`, `.CLINISTRYMAROOMING`, and `.CLINISTRYDOWNTIME` blocks.
