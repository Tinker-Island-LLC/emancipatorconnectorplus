# Emancipator Connector+ — End User License Agreement (EULA)

**EULA version:** `2026-07-26.1`

**IMPORTANT — READ CAREFULLY.** This End User License Agreement (“**Agreement**”) is a legally binding contract between you (“**you**,” “**User**,” “**member**,” or “**supporter**”) and **Tinker Island, LLC** (“**Licensor**,” “**we**,” or “**us**”), the developer and provider of Emancipator Connector+ (the “**Software**”).

By installing, copying, launching, clicking **Agree**, becoming a member/supporter, or otherwise using the Software, you accept this Agreement in full. If you do not agree, do not install or use the Software and click **Decline**.

This is a clickwrap license. Electronic acceptance is as binding as a signed writing.

---

## 1. Definitions

- **Software** means Emancipator Connector+, including executables, libraries, plugins, documentation, updates, and any accompanying materials you receive from Licensor or an authorized channel.
- **License File** means a signed `emancipator-license.json` (or successor) issued by Licensor that authorizes use of the Software for a stated period and, where applicable, bound identifiers (e.g. email, MLM2 device serial).
- **Device Credentials** means `mlm2-license.json` or other KMS/session material used to authenticate with MLM2 Pro hardware or related cloud services.
- **Authorized Device** means the MLM2 Pro (or successor) hardware whose serial is bound in your License File, when a serial binding is present.
- **Membership** / **support** means any paid or unpaid contribution, subscription, patronage, license fee, or similar payment you make to Licensor in connection with the Software.

---

## 2. Affiliation; no endorsement

Emancipator Connector+, developed and provided by **Tinker Island, LLC**, is an **independent** project. It is **not** affiliated with, endorsed by, sponsored by, partnered with, approved by, or otherwise connected to **Rapsodo**, **GSPro**, or any other third-party company, product, or brand.

All third-party names, logos, and trademarks (including without limitation Rapsodo®, MLM2 Pro®, GSPro, and related marks) are the property of their respective owners and are used in this Agreement and in the Software **solely** for purposes of identification and compatibility description. No sponsorship, endorsement, or joint venture is implied.

---

## 3. License grant

Subject to your continuous compliance with this Agreement and a valid, unexpired, unrevoked License File (when required by the build), Licensor grants you a **personal, limited, revocable, non-exclusive, non-transferable, non-sublicensable** license to install and run the Software solely for your own lawful use with hardware and accounts you are authorized to use.

This is a **license, not a sale**. No title or ownership in the Software passes to you. All rights not expressly granted are reserved by Licensor and its licensors.

---

## 4. Conditions of use

You may:

- Install and run the Software on computers you control, solely as permitted by your License File.
- Connect the Software to an Authorized Device and to third-party simulators or tools the Software is designed to support, subject to those third parties’ terms.
- Keep one backup copy of the Software solely for archival/disaster-recovery purposes, provided the backup remains under your exclusive control and is not used concurrently as a second working installation beyond what your License File allows.

You must:

- Keep License Files and Device Credentials confidential and secure.
- Use the Software only in compliance with applicable law and with third-party terms that apply to hardware, firmware, cloud services, and simulators you connect.
- Promptly stop using and delete the Software and related License Files if your license expires, is revoked, or this Agreement terminates.

---

## 5. Restrictions

Except to the limited extent that applicable law expressly prohibits these restrictions (and then only to that minimum extent), you **must not**, and must not permit any third party to:

1. **Copy, distribute, publish, lease, rent, lend, sell, sublicense, or otherwise transfer** the Software, installers, archives, License Files, Device Credentials, keys, or access credentials.
2. **Make the Software available** to others (including shared sim-bay PCs, hosting, SaaS, paid access, or multi-user deployment) without Licensor’s prior written consent.
3. **Reverse engineer, decompile, disassemble, decrypt, or otherwise attempt to derive** source code, protocols, algorithms, keys, or non-public interfaces from the Software, except where mandatory law cannot be waived and only after written notice to Licensor where required.
4. **Circumvent, disable, bypass, or interfere with** license checks, expiry, serial binding, authenticity checks, or any technical protection measure.
5. **Modify, adapt, translate, or create derivative works** of the Software, or remove/alter copyright, trademark, or proprietary notices.
6. **Share, publish, or leak** License Files, Device Credentials, Rapsodo or other account credentials, private keys, unreleased features, or confidential documentation.
7. **Use the Software to infringe**, misappropriate, or violate the rights of Licensor, Rapsodo, GSPro, or any other third party, or to access services or hardware without authorization.
8. **Use automated means** to attack, scrape, overload, or probe Licensor systems or related services except as expressly permitted for ordinary product use.
9. **Export or re-export** the Software in violation of U.S. or other applicable export control or sanctions laws.
10. **Misrepresent** that the Software is an official Rapsodo or GSPro product, or that Licensor is affiliated with those companies.

---

## 6. Third-party device access; interoperability risk

Emancipator Connector+ integrates with hardware and software that **we do not control**. In particular, **Rapsodo** may at any time modify firmware, protocols, authentication, licensing, APIs, cloud services, or device behavior in ways that **restrict, degrade, or eliminate** this project’s ability to obtain data from, or interact with, MLM2 Pro devices (or successor devices).

**GSPro** and other simulators, operating systems, drivers, and runtimes may likewise change in ways that break or limit interoperability.

Such changes may affect access to features and metrics including, **without limitation**, Video Replay, Angle of Attack, and Club Path, as well as other present or future capabilities. The examples above are **illustrative only** and do not limit the scope of possible impact.

We will use commercially reasonable efforts to preserve existing functionality where feasible. **No warranty or guarantee is made**—express or implied—that any feature, data field, or integration path will remain available, complete, accurate, or compatible with future Rapsodo, GSPro, or other third-party releases.

Membership contributions and license fees support ongoing development and maintenance. They do **not** constitute a service-level agreement, entitlement to specific third-party device capabilities, or assurance of uninterrupted access to any Rapsodo-controlled (or other third-party-controlled) feature or dataset.

By installing, using, or becoming a member/supporter of the Software, you **acknowledge and accept** these limitations.

---

## 7. Membership, payments, and no refunds

Membership contributions, license fees, donations, and other support payments are **voluntary support for ongoing development and maintenance** (or, where applicable, payment for a time-limited license grant under this Agreement). They are **not**:

- a service-level agreement;
- a guarantee of any particular feature set, metric, or third-party integration;
- insurance against Rapsodo, GSPro, or other third-party changes; or
- a purchase of ownership in the Software or in Tinker Island, LLC.

**All fees, membership contributions, and support payments are final and non-refundable**, including if interoperability with Rapsodo, GSPro, or any other third party is reduced or lost; if features are removed or change; if your License File expires or is revoked for breach; or if you stop using the Software—**except where a refund is required by non-waivable applicable law**.

Where the law requires a refund right, that right applies only to the minimum extent required.

---

## 8. Two different credential files

| File | Purpose |
|------|---------|
| `emancipator-license.json` | **App** license — signed by Licensor; may gate running this build (expiry, email, serial, terms version). |
| `mlm2-license.json` | **Device** / KMS credentials — authenticates to MLM2 Pro hardware or related services. |

Possession of one does **not** grant the other. Device Credentials remain confidential and are not owned by you as transferable property of Licensor’s Software license. Third-party account and hardware relationships remain between you and those providers. Licensor does not sell or warrant Rapsodo subscriptions, GSPro licenses, or hardware.

---

## 9. Ownership; feedback

The Software, including all copies, updates, and related intellectual property, is and remains the exclusive property of Licensor and its licensors. Feedback, suggestions, bug reports, logs, and similar materials you provide may be used by Licensor without restriction, attribution, or compensation, and you assign (or irrevocably license, where assignment is ineffective) all rights in such feedback to Licensor for that purpose.

Confidential pre-release builds, private docs, and unreleased behavior must not be disclosed publicly without Licensor’s prior written consent. Private bug reports to Licensor are permitted.

---

## 10. Updates; changed terms

Licensor may provide updates, patches, or new builds that modify or replace the Software. Continued use of a build that presents a new **EULA version** / `TermsVersion` requires acceptance of the then-current Agreement. Material changes are identified by bumping the version string (for example in this document and in signed License Files). Prior acceptance of an older version does **not** authorize use under a newer required version.

---

## 11. Third-party components and services

The Software may include or interoperate with third-party libraries, runtimes, hardware, firmware, cloud APIs, and simulators. Those components and services are governed by their own terms and privacy policies. Licensor is not responsible for third-party availability, accuracy, fees, outages, or breaches. Your use of third-party services is at your own risk and subject to Section 6.

---

## 12. Disclaimer of warranties

THE SOFTWARE IS PROVIDED **“AS IS”** AND **“AS AVAILABLE,”** WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT, ACCURACY, QUIET ENJOYMENT, OR THAT THE SOFTWARE WILL BE UNINTERRUPTED, ERROR-FREE, SECURE, OR COMPATIBLE WITH ANY PARTICULAR FIRMWARE, HARDWARE, OS, RAPSODO RELEASE, GSPRO RELEASE, OR SIMULATOR VERSION.

WITHOUT LIMITING THE FOREGOING, LICENSOR DOES NOT WARRANT THAT THE SOFTWARE WILL CONTINUE TO OBTAIN ANY PARTICULAR DATA FROM MLM2 PRO DEVICES, OR THAT ANY INTEGRATION WITH RAPSODO OR GSPRO WILL REMAIN AVAILABLE.

You assume all risk arising from use of the Software, including risk of data loss, corrupted settings, failed rounds, downtime, lost features due to third-party changes, or hardware/firmware interaction issues, to the maximum extent permitted by law.

Some jurisdictions do not allow exclusion of certain warranties; in those jurisdictions, exclusions apply to the fullest extent permitted.

---

## 13. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, LICENSOR AND ITS SUPPLIERS WILL NOT BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR ANY LOSS OF PROFITS, REVENUE, DATA, GOODWILL, OR BUSINESS OPPORTUNITY, WHETHER BASED IN CONTRACT, TORT (INCLUDING NEGLIGENCE), STRICT LIABILITY, OR OTHERWISE, EVEN IF ADVISED OF THE POSSIBILITY—INCLUDING DAMAGES ARISING FROM RAPSODO, GSPRO, OR OTHER THIRD-PARTY CHANGES THAT IMPAIR INTEROPERABILITY.

TO THE MAXIMUM EXTENT PERMITTED BY LAW, LICENSOR’S TOTAL AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THE SOFTWARE OR THIS AGREEMENT WILL NOT EXCEED THE GREATER OF (A) THE AMOUNTS YOU PAID LICENSOR SPECIFICALLY FOR THE LICENSE OR MEMBERSHIP GIVING RISE TO THE CLAIM DURING THE TWELVE (12) MONTHS BEFORE THE CLAIM, OR (B) **ONE HUNDRED U.S. DOLLARS (US $100)**.

The foregoing limitations are fundamental elements of the bargain and apply even if any remedy fails of its essential purpose.

---

## 14. Indemnification

You will defend, indemnify, and hold harmless Licensor and its officers, members, contractors, and agents from and against any claims, damages, losses, costs, and expenses (including reasonable attorneys’ fees) arising out of or related to: (a) your use or misuse of the Software; (b) your breach of this Agreement; (c) your violation of law or third-party rights (including Rapsodo or GSPro terms); or (d) unauthorized distribution or circumvention involving materials under your control.

---

## 15. Term and termination

This Agreement is effective upon acceptance and continues until terminated. Your license ends automatically on the earliest of: (a) expiry of your License File’s `ExpiresUtc` (when applicable); (b) revocation by Licensor; (c) your breach of this Agreement; or (d) your cessation of use and deletion of the Software.

Upon termination you must immediately stop all use and destroy or permanently delete all copies of the Software, License Files, and related confidential materials in your possession or control, except copies you are legally required to retain (which remain subject to confidentiality and non-use). Sections that by their nature should survive (including affiliation disclaimers, third-party risk, no-refunds, ownership, disclaimers, limitations, indemnification, and governing law) survive termination.

Licensor may discontinue the Software or refuse future licenses at any time. Discontinuation or loss of third-party interoperability does not create a refund obligation except as required by non-waivable law (see Section 7).

---

## 16. Privacy; telemetry and logs

The Software may write local logs and diagnostic files on your machine. If you send logs, screenshots, or recordings to Licensor for support, you represent that you have the right to share them and that they do not unnecessarily include third-party personal data. Licensor’s handling of materials you voluntarily submit is for support and product improvement unless a separate privacy notice states otherwise.

---

## 17. Export and sanctions compliance

You represent that you are not located in, under the control of, or a national/resident of any country or person subject to comprehensive U.S. embargoes or denied-party restrictions that would prohibit receiving the Software, and that you will not use the Software for prohibited end uses under applicable export or sanctions law.

---

## 18. Governing law; disputes

This Agreement is governed by the laws of the United States and the State of Texas, excluding conflict-of-law rules. Subject to mandatory consumer protections that cannot be waived in your place of residence, exclusive venue for disputes lies in state or federal courts located in Texas, and you consent to personal jurisdiction there. The U.N. Convention on Contracts for the International Sale of Goods does not apply.

If you are a consumer in a jurisdiction that prohibits the foregoing venue or governing-law choice, those local mandatory rules control to the required extent only.

---

## 19. Miscellaneous

- **Entire agreement.** This Agreement (together with your License File and any written addendum from Licensor) is the entire agreement regarding the Software and supersedes prior proposals or understandings on that subject.
- **Severability.** If any provision is held unenforceable, it will be modified to the minimum extent necessary to make it enforceable, and the remainder remains in effect.
- **No waiver.** Failure to enforce a provision is not a waiver of future enforcement.
- **Assignment.** You may not assign this Agreement without Licensor’s prior written consent. Licensor may assign freely. Any attempted prohibited assignment is void.
- **No third-party beneficiaries.** Except as expressly stated, no third party has rights under this Agreement. Rapsodo and GSPro are not parties to this Agreement and have no obligations to you hereunder.
- **Notices.** Licensor may provide notices via the Software UI, accompanying documentation, or the contact channel used to deliver your license or membership.
- **Headings.** Headings are for convenience only.
- **Language.** The English version controls if translated.
- **Relationship.** Nothing creates a partnership, employment, agency, joint venture, or affiliation with Rapsodo, GSPro, or any other third party.

---

## 20. Acknowledgement

BY CLICKING **AGREE**, OR BY INSTALLING OR USING THE SOFTWARE, YOU ACKNOWLEDGE THAT YOU HAVE READ THIS AGREEMENT (INCLUDING THE **AFFILIATION**, **THIRD-PARTY INTEROPERABILITY**, AND **NO-REFUNDS** SECTIONS), UNDERSTAND IT, AND AGREE TO BE BOUND BY ITS TERMS. IF YOU DO NOT AGREE, CLICK **DECLINE** AND DO NOT USE THE SOFTWARE.

**Acceptance record:** Agreeing in the application UI for EULA version `2026-07-26.1`, or running under a signed License File whose `TermsVersion` is `2026-07-26.1`, constitutes acceptance of this document.
