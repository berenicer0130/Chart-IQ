# ChartIQ | My Health Record

**Your health. Your information.**

Developed by Berenice Ruiz  
HL7 Break the Code — Fall 2026

## About ChartIQ

ChartIQ is a patient-facing healthcare application designed to make health information more accessible, understandable, and shareable.

As a Health Information Management Technology student, I developed ChartIQ to explore healthcare interoperability, patient access to health information, and the practical application of HL7 FHIR standards.

## Launch the Application

[Access ChartIQ](https://berenicer0130.github.io/Chart-IQ/)

### How to Use ChartIQ

1. Open ChartIQ using the link above.
2. Select Sign in.
3. Choose a synthetic patient from the SMART Health IT sandbox.
4. Review the patient's demographic information and recent health results.
5. Select Create health link.
6. Scan the generated QR code or open the provided link in a browser.
7. Review the shared patient summary in the external viewer.

## Features

- SMART on FHIR patient authorization
- Patient demographics
- Height and blood pressure results
- HDL and LDL cholesterol results
- Patient-friendly dashboard
- International Patient Summary (IPS) generation
- AES-256-GCM encryption
- SMART Health Link generation
- Scannable QR codes
- Patient sign-out functionality

## Technologies Used

- HTML5
- CSS
- JavaScript
- JSON
- HL7 FHIR R4
- SMART on FHIR
- International Patient Summary (IPS)
- SMART Health Links
- JOSE encryption library
- QRCode.js
- GitHub Pages

## How ChartIQ Works

1. Retrieve: Obtain patient information from the FHIR sandbox.
2. Assemble: Organize patient resources into an IPS document Bundle.
3. Encrypt: Encrypt the patient summary.
4. Upload: Send the encrypted summary to a demo hosting service.
5. Share: Generate a SMART Health Link and QR code that a compatible viewer can use to retrieve and decrypt the summary.

The shared summary includes available conditions, allergies, medication requests, immunizations, and clinical observations.

## Project Files

| File | Purpose |
| --- | --- |
| index.html | Patient dashboard and sharing functionality |
| launch.html | SMART on FHIR patient authorization |
| health.html | Application hosting verification |
| README.md | Project documentation |

## Testing

ChartIQ has been tested using synthetic patient data from the SMART Health IT sandbox.

Testing included patient authorization, retrieving clinical observations, generating a SMART Health Link, scanning a QR code, and successfully viewing the patient summary in an external viewer.

[Application Health Check](https://berenicer0130.github.io/Chart-IQ/health.html)

## Privacy and Limitations

ChartIQ is an educational prototype intended for synthetic patient data only. It uses read-only FHIR permissions and does not modify patient records.

The sharing functionality uses a public demonstration hosting service. ChartIQ has not been validated for production clinical use, and real patient information must not be used.

## Learning Outcomes

Through this project, I gained hands-on experience in healthcare interoperability, FHIR resources, API integration, patient authorization, health information exchange, encryption, application testing, and technical documentation.

## Acknowledgments

Developed through HL7 International's Break the Code program using its SMART Patient App starter repository, course materials, and AI-assisted development.

[Original Starter Repository](https://github.com/samoanGuy7/Smart-App)
