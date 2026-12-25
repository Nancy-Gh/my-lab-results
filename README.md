# My Lab Results (SMART on FHIR patient app)

- **Live app:** https://nancy-gh.github.io/my-lab-results/
- **Source code:** https://github.com/Nancy-Gh/my-lab-results

## Try it

Launch mode: **standalone patient launch**. There is nothing to type or configure.

1. Open https://nancy-gh.github.io/my-lab-results/launch.html
2. The SMART Health IT R4 sandbox opens. Choose the patient **Abdul Koepp** and approve the request.
3. You are in when the page shows **Abdul Koepp** under *Patient*.
4. Type `cholesterol` in the lab search box. Only cholesterol results remain, newest first.

Sandbox data can be reset, so a test patient may change or disappear.
To see height, blood pressure, HDL and LDL, try the patient **Abe604 Merle11 White193**.

## 1. Purpose and what I added

**For:** patients. **Problem:** a result is hard to find in a long, mixed record before an appointment.
**What a patient can do:** see key measures, search lab results, review the rest of the record, and create a SMART Health Link.

This app is a fork of [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App). Changes:

- Lab results only (vital signs no longer mixed in), newest first, with dates and a search box
- A table of the latest height, blood pressure, HDL and LDL, with units and dates
- All pages of each search are read, not only the first 20 results
- Problems separated into active and resolved or inactive
- "The server returned none" and "Could not load" are shown differently

## 2. FHIR data

Sandbox: [SMART Health IT R4](https://launch.smarthealthit.org/). The code is in `loadSummary` and `search` in `index.html`.

| Request | Used for |
| --- | --- |
| `Patient/{id}` | Name, gender, birth date, age |
| `Observation?patient={id}&category=laboratory` | Lab results list |
| `Observation?patient={id}&code=...` (LOINC) | Height 8302-2, blood pressure 85354-9, 55284-4, HDL 2085-9, LDL 18262-6, 13457-7, 2089-1 |
| `Condition?patient={id}` | Problems |
| `AllergyIntolerance?patient={id}` | Allergies |
| `MedicationRequest?patient={id}` | Medications and their status |
| `Immunization?patient={id}` | Immunizations |

Every resource points to the same patient, which is why each search uses `patient={id}`.
The app sorts observations by date. Blood pressure is one Observation with two components (systolic and diastolic).

## 3. SMART on FHIR sign-in

Library: the SMART on FHIR JavaScript client, `fhirclient` 3.0.1.

| Setting | In this app |
| --- | --- |
| Launch type | Standalone patient launch. It starts at `launch.html`; the `3` in `launchOptions` selects patient sign-in |
| FHIR server (`iss`) | `sandboxIss` in `launch.html`. The library reads the server's SMART configuration to find the sign-in and token addresses |
| Client ID | `my_web_app`. A public identifier. This app has no client secret |
| Redirect URI | `index.html`, sent as `https://nancy-gh.github.io/my-lab-results/index.html`. A server with registered apps requires an exact match |
| Start authorization | `FHIR.oauth2.authorize()` in `launch.html` |
| Complete authorization | `FHIR.oauth2.ready()` in `index.html` exchanges the returned code for an access token |

**Workflow:** after you approve, the sandbox returns an authorization code. `FHIR.oauth2.ready()` exchanges it for an access token, and the library sends that token with each FHIR request. The token response also identifies the patient chosen at sign-in (the patient context). The app reads it as `client.patient.id` and uses it in every search.

| Scope | Why |
| --- | --- |
| `launch/patient` | Ask for a patient to be selected |
| `openid`, `fhirUser` | Identify the signed-in user |
| `patient/Patient.read` | Name and birth date |
| `patient/Observation.read` | Labs and key measures |
| `patient/Condition.read` | Problems |
| `patient/AllergyIntolerance.read` | Allergies |
| `patient/MedicationRequest.read` | Medications |
| `patient/Immunization.read` | Immunizations |

All data access is read-only. A server may grant fewer scopes than requested; a section that cannot be read says "Could not load".

## 4. Accurate and understandable information

- Values are shown with units and dates.
- A missing measure shows **Not recorded**.
- An empty search says, for example, *The server returned no allergy records.* It never says "no known allergies".
- A failed request says **Could not load**.

## 5. Responsible development

- **Synthetic data only.** No real patient information.
- **Secrets:** there is no client secret, and no password or token is stored in this repository. The access token stays in the browser session, and **Sign out** clears it.
- **Limitations:** tested with a sandbox only; not for medical decisions. The lab search matches test names only. Values are not flagged as high or low. Only the codes listed above count for the four measures.

## 6. Kill the Clipboard (SMART Health Link)

**Create health link** builds an International Patient Summary, encrypts it in the browser, uploads the encrypted file to the public [SHL demo server](https://api.vaxx.link), and shows a QR code.

- **Shared:** patient details, problems, allergies, medications, immunizations and the 20 newest lab results.
- **Less retyping:** a clinic scans one code instead of the patient writing out their history.
- **The recipient can open:** the summary in the [SHL viewer](https://viewer.tcpdev.org/).
- **Works:** creating, scanning and viewing. **Not built:** expiry, passcode, revoking a link, importing into a clinic system.
- Anyone who has the link or QR code can open the summary, so use it with synthetic data only.
