# Aarogyam - Unified Healthcare Platform

Aarogyam is a modern, unified healthcare platform designed to connect patients, doctors, and government health schemes through a single, intuitive interface. Built with a focus on user experience and data security, it aims to streamline healthcare management for everyone.

## Technologies Used

This project is built with a modern, robust stack:

- **Vite**: For a lightning-fast development experience.
- **React**: For building a dynamic and responsive user interface.
- **TypeScript**: For type safety and improved code quality.
- **shadcn/ui**: For a beautiful and accessible component library.
- **Tailwind CSS**: For a utility-first CSS framework that allows for rapid UI development.
- **React Router DOM**: for handling routing within the application.

## Core Features

- **Role-Based Dashboards**: Separate, tailored dashboards for patients and doctors.
- **QR Code & NFC Integration**: For quick identification and seamless authentication.
- **Family Management**: Allows users to manage the health records of their family members.
- **Recent Visits**: A comprehensive history of all medical consultations.

## IVR (Interactive Voice Response): Healthcare for All

> At Aarogyam, we believe that technology should never be a barrier to healthcare. Our IVR feature is a testament to this commitment, ensuring that every citizen can access their medical information, even without a smartphone or internet access.

To bridge the digital divide, Aarogyam incorporates a powerful IVR system that allows users to retrieve their prescription details over a simple phone call. This is particularly beneficial for:

-   **Elderly Citizens**: Who may not be comfortable with mobile apps.
-   **Rural Communities**: Where internet penetration might be low.
-   **Visually Impaired Users**: Who can listen to their prescriptions.
-   **Anyone without a Smartphone**: Ensuring no one is left behind.

### How It Works

1.  **Dial In**: Users call a dedicated, toll-free number.
2.  **Simple Authentication**: They authenticate themselves using their ABHA ID with the help of on-call instructions.
3.  **Listen to Prescriptions**: The system clearly reads out the most recent prescription from their unified health record.

This feature is a cornerstone of Aarogyam's mission to provide equitable and accessible healthcare for all.

## Access Control Features

To ensure data privacy and security, Aarogyam implements the following access control rules:

- **Family Member Access**: When a family member's ABHA ID is added, the primary user gains permanent view access to their records. This access is revoked only when the family member is deleted from the user's profile.

- **Doctor Access (NFC/QR)**: When a doctor logs in by scanning a patient's QR code or NFC card, they are granted temporary access to the patient's records. This access is automatically revoked once the medical history for that visit is submitted, ensuring the session is closed securely.

- **Citizen Self-Access (NFC/QR)**: When a citizen scans their own QR code or taps their NFC card, they are granted a temporary 5-minute session to view their own medical data. This is a security measure to prevent unauthorized access on public or shared devices.

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

You need to have Node.js and npm installed on your machine.

### Installation

1. Clone the repo
   ```sh
   git clone <YOUR_PROJECT_GIT_URL>
   ```
2. Navigate to the project directory
   ```sh
   cd Aarogyam
   ```
3. Install NPM packages
   ```sh
   npm install
   ```
4. Start the development server
   ```sh
   npm run dev
   ```

