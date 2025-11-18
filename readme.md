# PII Protector Browser Extension

Protect personal data leaks before they happen.

## 🚀 Features

- Detect Aadhaar, PAN, Email, Phone, Credit Cards
- Supports PDF, Image (OCR), Text
- Multi-language OCR: Hindi, Tamil, Telugu, Malayalam, Kannada
- Encryption using Fernet (AES)
- Redact or mask sensitive data
- Works as a Browser Extension + API backend

## 🧰 Tech Stack

- FastAPI
- Tesseract OCR + pytesseract
- JavaScript/TypeScript (Extension)
- Cryptography/Fernet
- PDFPlumber, PyPDF2
- React (optional for UI)

## 📦 Modules

| Folder      | Purpose                           |
|-------------|-----------------------------------|
| /backend    | FastAPI server for detection      |
| /extension  | Browser Extension (Manifest V3)   |
| /docs       | Architecture, diagrams, reports   |

