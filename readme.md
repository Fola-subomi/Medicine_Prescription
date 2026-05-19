An AI-powered forensic analysis tool that determines whether an uploaded prescription image is authentic, suspicious, or likely fake. Built with React and the Anthropic Claude API.

---

## Overview

Performs an 8-point verification matrix on prescription images, checking for the key authenticity markers that pharmacists and fraud investigators look for. It returns a structured verdict with confidence scores, per-check results, detected red flags, and recommended actions.

> ⚠️ **Disclaimer:** This tool is for educational and preliminary screening purposes only. It is not a substitute for licensed pharmacist verification or law enforcement investigation.

---

## Features

- **Drag-and-drop upload** — accepts PNG, JPG, and WEBP prescription images
- **8-point verification matrix** — checks prescriber info, patient info, drug details, date validity, signature, security features, formatting, and red flags
- **Verdict classification** — `AUTHENTIC`, `SUSPICIOUS`, or `LIKELY FAKE`
- **Confidence score** — percentage confidence in the verdict
- **Risk score** — visual risk bar from 0–100
- **Detailed per-check results** — each check rated PASS / WARN / FAIL with explanatory notes
- **Red flags list** — specific issues detected in the prescription
- **Recommended actions** — next steps based on findings

---

## How It Works

### Pipeline Flow

```
Upload Image
     │
     ▼
Base64 Encode (FileReader API)
     │
     ▼
POST /v1/messages  ──►  Claude Vision Model
     │                  (with forensic system prompt)
     ▼
Parse JSON Response
     │
     ▼
Render Verdict + 8-Point Matrix
```

### Verification Checks

| Check | What It Looks For |
|---|---|
| **Prescriber Info** | Name, credentials (MD/DO/NP), license number, DEA number, address, phone |
| **Patient Info** | Full name, date of birth, address |
| **Drug Details** | Drug name, dosage, quantity, Sig (instructions), refills |
| **Date Validity** | Date present, correctly formatted, not expired |
| **Signature** | Handwritten or secure electronic signature present |
| **Security Features** | Watermarks, Rx serial number, tamper-evident features, official letterhead |
| **Formatting** | Professional layout consistent with legitimate prescriptions |
| **Red Flag Scan** | Alterations, erasures, unusual quantities, multiple controlled substances, missing fields |

### Response Schema

The AI returns a structured JSON object:

```json
{
  "verdict": "AUTHENTIC | SUSPICIOUS | LIKELY_FAKE",
  "confidence": 85,
  "risk_score": 20,
  "summary": "One-sentence summary of findings",
  "checks": {
    "prescriber_info":    { "status": "PASS|FAIL|WARN", "notes": "..." },
    "patient_info":       { "status": "PASS|FAIL|WARN", "notes": "..." },
    "drug_details":       { "status": "PASS|FAIL|WARN", "notes": "..." },
    "date_validity":      { "status": "PASS|FAIL|WARN", "notes": "..." },
    "signature":          { "status": "PASS|FAIL|WARN", "notes": "..." },
    "security_features":  { "status": "PASS|FAIL|WARN", "notes": "..." },
    "formatting":         { "status": "PASS|FAIL|WARN", "notes": "..." },
    "red_flags":          { "status": "PASS|FAIL|WARN", "notes": "..." }
  },
  "red_flags_found": ["list of specific issues"],
  "recommendations": ["list of recommended actions"]
}
```

---

- Analysis quality depends on image clarity and resolution — blurry or low-contrast uploads may yield lower confidence scores
- The model cannot verify a prescriber's license against live databases
- Results are probabilistic, not definitive — always confirm with a licensed pharmacist
- Not suitable for use as legal evidence

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss the proposed change.

