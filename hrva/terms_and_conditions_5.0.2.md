<!--
HRVA v5.0.2 — November 30, 2026. Published text (marcwills-legal; first published as v5.0.1, relabelled v5.0.2 the same day, content unchanged). Source: the 4.0.0 text plus
milestones/update501/legal_review_501.md (T1–T3; Claude Code in HRVA Linux, 2026-11-30).
"Last updated" must equal kLegalConsentVersion in the app (2026-11-30).
-->

# Terms and Conditions — MARCWILLS HRVA

**Last updated:** November 30, 2026
**Developer:** Kukuh Pambuka Putra · MARCWILLS HRVA v5.0.2 · **Effective:** November 30, 2026
**Contact:** kukuh.pambuka@outlook.com

---

## 1. Acceptance of Terms

By downloading, installing, or using MARCWILLS HRVA ("the App"), you agree to be
bound by these Terms and Conditions. If you do not agree to these terms, do not use
the App.

---

## 2. Description of the App

MARCWILLS HRVA is a heart rate variability (HRV) analyzer designed for sport
science research, exercise physiology, and wellness monitoring. The App acquires
physiological data from a Polar H10 chest belt sensor via Bluetooth Low Energy
(BLE) and provides:

- Real-time HR monitoring and HRV analysis (Stationary Mode)
- Activity monitoring with Karvonen-based intensity guidance (Activity Mode)
- ECG waveform display and recording, an R-peak check against the sensor's RR
  intervals and a signal-quality index; Poincaré plot visualization
- Handling of sensor disconnections: a recording continues across a Bluetooth
  drop, and each gap is recorded and shown, never filled in
- Session summary reports with pre-post HRV comparison, also as a PDF
- Session markers (numbered events, body-position changes, segments)
  placed during a recording
- Export of session files through the system Share Sheet or into a folder you
  choose, an export of a whole session as one encrypted `.hrva` file, and an
  export of the App's complete database as a backup

---

## 3. Required Hardware

Use of this App requires a **Polar H10 chest belt sensor** (sold separately). The
developer is not affiliated with Polar Electro Oy. Purchase and use of the Polar
H10 is subject to Polar's own terms and conditions.

---

## 4. Intended Use

This App is intended exclusively for:

- Academic and scientific research purposes
- Sport science and exercise physiology research
- Athletic training and recovery monitoring
- Use by qualified researchers, educators, coaches, and trained professionals
- Education: students, including students under 18, learning how heart rate is
  recorded

Because the App is built for research, it is normally operated by users aged 18
and above. A student under 18 may use it for learning, preferably with a teacher,
parent or guardian present. The App has no account, no advertising and no internet
access, and it does not transmit data, so using it does not itself send a
student's information anywhere. The other sections of these Terms still apply, in
particular Section 5 (not a medical device), Section 6 (physical activity) and
Section 7 (consent and privacy, which for minors includes parental or guardian
consent where required — the responsibility of the researcher or teacher running
the session).

This App is **not** intended for:

- Clinical diagnosis, medical treatment, or therapeutic use
- Emergency or life-critical monitoring
- Use as a medical device under any regulatory definition
- Use as a substitute for professional medical advice

---

## 5. Medical Disclaimer

> **MARCWILLS HRVA IS NOT A MEDICAL DEVICE.** The App and its outputs are
> intended for research and wellness purposes only. They should not be used to
> diagnose, treat, cure, or prevent any medical condition. Results have not been
> validated against clinical-grade ECG or other gold-standard medical measurement
> methods. See the full [Medical Disclaimer](disclaimer) for details.

---

## 6. Activity Mode — User Responsibility

When using Activity Mode, you acknowledge and agree that:

- Intensity targets set in the App are based on the Karvonen heart rate reserve
  formula and are for reference purposes only
- You are solely responsible for assessing your fitness and health status before
  engaging in physical activity
- You should consult a healthcare professional before beginning any exercise
  program, particularly if you have known cardiovascular or health conditions
- Vibration and audio alerts (intensity alerts and the sensor-disconnection
  vibration) are informational only, are not guaranteed to be delivered (for
  example when the operating system suspends the App with the screen off), and do not
  constitute exercise prescription or medical guidance
- The developer is not responsible for any injury or adverse health event arising
  from physical activity undertaken while using the App
- The App only records and displays heart rate. It does not design, prescribe,
  control or supervise the activity. The person or body that plans and runs the
  activity (for example the researcher, teacher or coach) is fully responsible
  for its design, for assessing participants' health and fitness beforehand, and
  for supervising it. Injury or physiological problems that occur during an
  Activity Mode recording arise from the activity, not from the App's recording,
  and are that party's responsibility, not the developer's

**ECG waveform.** In Stationary Mode the App displays an ECG waveform. The App
may save the ECG and detect R peaks in it to check signal quality; it measures no
wave widths or intervals (PR, QRS, QT) and gives no interpretation. It does not
replace a medical-grade (gold-standard) ECG and must not be used for diagnosis. If
you or anyone being recorded feels something concerning during a recording, see a
doctor for a precise diagnosis with a medical-grade ECG and appropriate care (see
the Medical Disclaimer).

---

## 7. Research Ethics Responsibility

When using this App to collect physiological data from human subjects, you are
solely responsible for:

- Obtaining appropriate informed consent from all research subjects
- Complying with your institution's ethics committee or IRB requirements
- Complying with applicable laws and guidelines (e.g., Declaration of Helsinki)
- Protecting the privacy and confidentiality of research subjects
- Managing every copy you export, including `.hrva` files and database backups
  that contain all registered participants' details, and removing those copies
  when a participant withdraws (deleting a session or participant inside the App
  does not delete exported copies)
- Deleting database backups and export-folder copies left by earlier versions of
  the App yourself: the App never deletes database backups, and its option to
  delete a session's export-folder copy removes only that session's own folder
- Removing copies of the App's data that Android may have stored in a Google
  account from versions up to v3.3.x, and copies that iCloud or a computer
  backup may hold of the App's data on iPhone and iPad, where that is required
  (see the Privacy Policy, Section 4)
- Deciding whether to enter a participant's name, a session name and session
  notes: since v5.0.0 they are included in exported `.hrva` files and the PDF
  report; leave them out, and do not write participant names in event-marker
  descriptions, when your protocol requires de-identified files
- Exporting the sessions you still need before updating the App when an update
  starts a new database (as v5.0.0 did): sessions from the earlier version are no
  longer shown or exported by the App afterwards
- Obtaining parental/guardian consent when subjects are minors

To help support these obligations, the App provides a mandatory subject code for
anonymized subject identification (see the [Privacy Policy](privacy_policy),
Section 2.1), and a Subject Registry that allows the same individual to be
registered separately, under a different code, for each distinct study — with no
automatic linkage between those registrations. These features are provided as
tools to help you meet informed consent and anonymization requirements; they do
not by themselves satisfy your ethics committee's or IRB's requirements, and you
remain solely responsible for ensuring your use of the App complies with those
requirements.

---

## 8. License

The developer grants you a limited, non-exclusive, non-transferable license to use
the App on Android and Apple (iPhone and iPad) devices that you own or control, subject to these Terms. If you obtain the App from the Apple App Store, Apple's standard end-user license agreement for licensed applications also applies; where it conflicts with these Terms on a matter it covers, Apple's terms prevail.

You may not:

- Copy, modify, or distribute the App
- Reverse engineer, decompile, or disassemble the App
- Use the App for commercial purposes without written permission from the
  developer
- Remove or alter any copyright, trademark, or other proprietary notices

---

## 9. Intellectual Property

The App, including its design, algorithms, visualizations, and documentation, is
the intellectual property of Kukuh Pambuka Putra. All rights are reserved.

The name "MARCWILLS" (Mount ARGa WILLis) and "MARCWILLS HRVA" are trademarks and
identifiers of the MARCWILLS physiological monitoring platform owned by Kukuh
Pambuka Putra.

The App was developed with AI coding assistance (Claude, Anthropic). All
intellectual property rights in the App remain exclusively with the developer.

---

## 10. Data and Privacy

Your use of the App is also governed by our [Privacy Policy](privacy_policy),
which is incorporated into these Terms by reference. All physiological data
collected by the App is stored on your device, and the App has no internet access.
Data leaves the App only when you export it, and exported copies are outside the
App's protection and your responsibility (see Privacy Policy, Section 6). The
encryption of `.hrva` files and its limits are described in the Privacy Policy,
Section 10.

---

## 11. Disclaimer of Warranties

THE APP IS PROVIDED "AS IS" AND "AS AVAILABLE" WITHOUT WARRANTIES OF ANY KIND,
EITHER EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO IMPLIED WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT.

The developer does not warrant that:

- The App will be error-free or uninterrupted
- Physiological measurements will be accurate or reliable under all conditions
- The App will meet your specific research requirements
- Intensity guidance in Activity Mode will be appropriate for your individual
  fitness level or health status

---

## 12. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE DEVELOPER SHALL NOT BE
LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES,
INCLUDING BUT NOT LIMITED TO: LOSS OF DATA OR RESEARCH RESULTS; PHYSICAL HARM
ARISING FROM MISUSE OF THE APP OR PHYSICAL ACTIVITY UNDERTAKEN WHILE USING THE
APP; OR DECISIONS MADE BASED ON APP OUTPUTS.

The developer's total liability for any claim arising from use of the App shall
not exceed the amount paid by you for the App.

---

## 13. Indemnification

You agree to indemnify and hold harmless the developer from any claims, damages,
losses, or expenses (including legal fees) arising from your use of the App,
violation of these Terms, or violation of any applicable law or third-party
rights.

---

## 14. Third-Party Services

The App uses the Polar SDK (provided by Polar Electro Oy) to communicate with
Polar H10 sensors. Use of Polar hardware and software is subject to Polar's own
terms and conditions. The developer is not responsible for any issues arising from
Polar's products or services.

---

## 15. Updates and Changes

The developer may update the App and these Terms at any time. Continued use of the
App after updates constitutes acceptance of the revised Terms. When a change to
these Terms, the Privacy Policy or the Medical Disclaimer is material, the App
asks you to read and agree again before it can be used. An update may start a new
database; the update notes and the Privacy Policy (Section 4) say so, and data
from the earlier version stays on the device until you delete it in Settings.

---

## 16. Governing Law

These Terms are governed by the laws of the Republic of Indonesia. Any disputes
arising from these Terms or use of the App shall be subject to the jurisdiction of
the courts of Indonesia.

Notwithstanding the foregoing, the developer reserves the right to comply with
mandatory consumer protection laws applicable in the user's country of residence
where required by law.

---

## Contact

For questions about these Terms and Conditions, contact:

**Kukuh Pambuka Putra**
Developer, MARCWILLS
Email: kukuh.pambuka@outlook.com

---

© 2026 Kukuh Pambuka Putra. All rights reserved.
MARCWILLS HRVA v5.0.2 · Developed with AI coding assistance (Claude, Anthropic)
[Privacy Policy](privacy_policy) · [Medical Disclaimer](disclaimer)
