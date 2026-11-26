# Wedding RSVP & Secure QR Code Guest Check-in

A client-delivered event admission solution built to streamline wedding guest registration, RSVP management and on-site QR code check-in.

**Developer:** Wagbz Automation  
**Project period:** August–September 2026  
**Live scanner:** https://wagbz.github.io/wedding-guest-checkin/  
**Repository:** https://github.com/wagbz/wedding-guest-checkin

> This repository contains the browser-based check-in application. The supporting RSVP, email and guest-record workflows use separately configured services.

## Project overview

Managing a guest list manually can make event admission slow and difficult to track. This project provides a digital workflow for registering invited guests, issuing unique QR codes and validating admission at the venue.

The scanner is designed for authorised admission staff. Staff enter a PIN, start the device camera and scan a guest's QR code. The application sends the PIN and scanned code to a separately deployed Cloudflare Worker, which handles the verification request against the guest records in Airtable.

## Key capabilities

- **Staff access check:** the scanner requests a staff PIN and checks access through the backend before enabling scanning.
- **Mobile camera scanning:** uses the device's rear-facing camera where available.
- **Guest verification:** sends scanned QR values to the backend for guest-record validation.
- **Admission outcomes:** displays a successful admission, an already-checked-in response or a rejection/error message.
- **Duplicate-scan handling:** includes a busy-state guard and a short repeat-scan guard in the browser; the backend must remain the source of truth for preventing duplicate admissions.
- **Scanner controls:** staff can start and stop the camera scanner.
- **Accessible feedback:** status messages are announced through an accessible live region.

## Application screenshots

These screenshots show the actual deployed scanner interface and its admission states. Guest QR codes and identifying details have been obscured for privacy.

### 1. Staff PIN entry

![Staff PIN entry screen](pin-entry.jpg)

### 2. Access granted

![Scanner access granted screen](access-granted.jpg)

### 3. Duplicate check-in prevention

![Already checked in warning](duplicate-checkin.jpg)

### 4. Successful guest admission

![Valid admission result](valid-admission.jpg)

## Guest journey and system workflow

The wider event workflow is:

```mermaid
flowchart TD
    A[Guest submits RSVP] --> B[Google Forms]
    B --> C[Google Apps Script]
    C --> D[Airtable guest records]
    C --> E[Generate unique QR code]
    E --> F[Send RSVP confirmation and QR by email]
    F --> G[Guest presents QR at venue]
    G --> H[GitHub Pages check-in scanner]
    H --> I[Staff PIN sent for backend verification]
    I --> J[Cloudflare Worker]
    J --> K[Airtable guest verification]
    K --> L{Admission status}
    L -->|Valid and not checked in| M[Admit guest and record check-in]
    L -->|Already checked in| N[Reject duplicate admission]
    L -->|Unknown or invalid QR| O[Reject admission]
```

The diagram describes the end-to-end workflow. The scanner's browser code is in this repository; Google Apps Script, Airtable and the Cloudflare Worker are configured separately.

## Technology stack

| Technology | Purpose |
|---|---|
| HTML, CSS and JavaScript | Scanner interface and browser behaviour |
| Html5Qrcode | Read QR codes using the device camera |
| GitHub Pages | Host the web-based scanner |
| Cloudflare Workers | Backend endpoint for access and check-in requests |
| Airtable | Guest records and check-in data |
| Google Forms | RSVP collection |
| Google Apps Script | RSVP processing and workflow automation |
| Email | RSVP confirmations and QR-code delivery |

## Application links

- **Live scanner:** https://wagbz.github.io/wedding-guest-checkin/
- **Source code:** https://github.com/wagbz/wedding-guest-checkin

## Run locally

1. Clone or download this repository.
2. Open `index.html` from a local development server.
3. Ensure the configured Cloudflare Worker endpoint is available and correctly configured.
4. Use a browser and device that support camera access. Camera access generally requires HTTPS or localhost.
5. Enter an authorised staff PIN to test the access check.

The scanner depends on the separately deployed backend and guest database. Opening the page alone does not provide a working check-in service.

## Deployment and security notes

The front end is published using GitHub Pages. The backend endpoint is a separately deployed Cloudflare Worker.

Before deploying your own instance:
- Configure the correct backend endpoint in `index.html`.
- Store PINs, API tokens and other secrets in backend environment variables or secret storage; do not commit them to this repository.
- Ensure the backend validates staff access and performs check-in updates securely.
- Make the backend enforce one-time admission atomically. Browser-side repeat-scan guards are only a user-experience safeguard and cannot prevent all duplicate requests.
- Restrict access to guest data and avoid exposing personal guest information in screenshots or public examples.

## Project contribution

This project demonstrates practical work in workflow automation, application integration, QR-code scanning, browser-based interfaces, backend API communication and event check-in process design.

---

**Built by Wagbz Automation**  
Practical automation solutions for smoother business and event operations.
