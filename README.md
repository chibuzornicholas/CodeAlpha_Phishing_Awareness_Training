# CodeAlpha_Phishing_Awareness_Training
Interactive Phishing Awareness Training presentation and educational module covering phishing email red flags, fake website detection, social engineering tactics, real-world case studies, and defensive best practices
# Phishing Awareness Training — CodeAlpha Cybersecurity Internship (Task 2)

An interactive security awareness training module designed to help employees, students, and everyday users identify, analyze, and defend against modern phishing and social engineering attacks.

## 📂 Repository Contents
* **`Phishing_Awareness_Training.pdf`** — Ready-to-view slide deck (renders directly in GitHub and LinkedIn Document Carousels)
* **`Phishing_Awareness_Training.pptx`** — Editable PowerPoint presentation source file for live training walkthroughs
* **`README.md`** — Module overview, key defensive takeaways, and interactive quiz reference

---

## 🎯 Training Modules Covered

1. **Introduction to Phishing & Attack Vectors**
   * Bulk Phishing, Spear Phishing, Whaling, Smishing (SMS), Vishing (Voice), and Quishing (QR Code Phishing)
2. **Recognizing Phishing Emails & Fake Websites**
   * Inspecting sender domains vs. display names (`@paypa1-support.com` vs. `@paypal.com`)
   * Detecting typosquatting, homograph domains, and mismatched hyperlink destinations
   * Identifying generic greetings, unexpected attachments (`.exe`, `.html`, `.iso`, macro-enabled `.docm`), and urgent credential prompts
3. **Psychological Triggers in Social Engineering**
   * **Urgency & Fear:** Account suspension warnings, unauthorized login alerts, and legal threats
   * **Authority:** Impersonation of IT support, HR, executives (CEO fraud), or financial institutions
   * **Curiosity & Greed:** Fake package delivery notifications, unexpected invoices, and prize/refund lures
4. **Real-World Phishing Case Studies**
   * **Credential Harvesting (Fake Microsoft 365 / SSO Login):** Cloned login portals capturing session tokens and passwords
   * **Business Email Compromise (BEC):** Spoofed executive requests for urgent wire transfers or gift cards
   * **Vishing & Helpdesk Impersonation:** Phone-based pretexting used to bypass multi-factor authentication (MFA) prompts
5. **Defensive Best Practices**
   * Enable phishing-resistant **Multi-Factor Authentication (MFA)** (FIDO2/passkeys or authenticator apps over SMS)
   * Hover over links to inspect the true destination URL before clicking
   * Verify sensitive requests out-of-band using a known, trusted phone number or internal channel
   * Never reuse passwords across corporate and personal accounts; use a password manager
   * Report suspicious messages immediately using your organization's phishing report button

---

## 🧠 Quick Reference: Phishing Red Flag Checklist
| Indicator | Legitimate Message | Phishing Attempt |
| :--- | :--- | :--- |
| **Sender Address** | Matches official company domain | Lookalike domain, free webmail, or mismatched reply-to |
| **Tone & Timing** | Routine, clear business context | Manufactured panic ("Act within 2 hours or lose access") |
| **Links & Attachments** | Points to verified HTTPS domain | Shortened URLs, IP addresses, or unexpected HTML/ZIP files |
| **Information Requested** | Never asks for passwords or MFA codes | Requests credentials, PINs, or payment details directly |

---

## 🚀 How to Use This Training
* **Self-Paced Review:** Open [`Phishing_Awareness_Training.pdf`](./Phishing_Awareness_Training.pdf) directly in GitHub to read through all slides and complete the scenario-based quiz questions.
* **Live Workshop / Presentation:** Download [`Phishing_Awareness_Training.pptx`](./Phishing_Awareness_Training.pptx) and present in full-screen slide show mode to run the interactive spot-the-phish scenarios with an audience.
