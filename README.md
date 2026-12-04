# CipherGuard

A client-side text encryption, decryption, and hashing web application built with Angular 19, Angular Material, and `crypto-js`.

Live Demo: [https://therama-dev.github.io/cipher-guard/](https://therama-dev.github.io/cipher-guard/)

## Features

- **Symmetric Encryption & Decryption**: AES, DES, 3DES (TripleDES), Rabbit, and RC4 using a secret key
- **Cryptographic Hashing**: MD5, SHA-1, SHA-256, SHA-512, and HMAC-SHA256
- **One-Click Copy**: Copy encrypted, decrypted, or hashed output directly to the clipboard
- **Interactive Feedback**: Angular Material snackbar notifications and input validation
- **Build Metadata**: Displays current application version and relative build timestamp via `update-env.js` and `BuildInfoService`

## Tech Stack

- **Framework**: Angular 19 (standalone components & Angular Signals)
- **UI**: Angular Material 19, Angular CDK (Clipboard), Bootstrap 5
- **Cryptography**: `crypto-js`
- **Language**: TypeScript

## Getting Started

### Prerequisites

- Node.js v20+
- npm

### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/therama-dev/cipher-guard.git
   cd cipher-guard
   ```

2. Install dependencies:
   ```sh
   npm install
   ```

3. Start the development server:
   ```sh
   npm start
   ```
   `prestart` automatically runs `node update-env.js` to populate `src/environments/environment.ts` with the version from `package.json` and the current timestamp. Open `http://localhost:4200/` in your browser.

## Available Scripts

- `npm start` — Update environment metadata and run `ng serve`
- `npm run build` — Build the app into `dist/cipher-guard`
- `npm run build:github` — Production build for GitHub Pages
- `npm test` — Run unit tests with Karma & Jasmine

## Deployment

Pushes to `master` trigger `.github/workflows/deploy.yml`, which bumps the version/changelog via `standard-version`, updates `src/environments/environment.prod.ts`, builds the Angular app, and deploys `dist/cipher-guard/browser` to the `gh-pages` branch.
