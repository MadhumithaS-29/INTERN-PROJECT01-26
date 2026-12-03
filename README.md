# Intern Project 2026 – Gold Estimate System

## Project Overview

This repository contains three UI design versions developed as part of the internship project **Gold Estimate System**.

The project explores different user interface designs and implementations for a jewellery gold estimation application. The designs focus on gold price calculation, customer details, jewellery estimation, and gold-rate management.

## Project Designs

### Design 01 – Initial UI Design

The first interface version of the Gold Estimate project where values are entered manually.

### Design 02 – Historical Gold Rate Estimation

A browser-based jewellery gold price calculator.

**Technologies Used:**
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- Metals.Dev API

**Features:**
- Customer details entry
- Manual gold-rate entry
- Historical gold-rate lookup using Metals.Dev API
- Gold weight and purity-related estimation inputs
- Making charges and wastage calculation
- GST calculation
- Live estimate preview
- Print/PDF support
- Recent estimates stored in browser localStorage

**How to Run:**

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser.

A Metals.Dev API key is required for historical gold-rate lookup. Manual calculation works without the API key.

### Design 03 – Gold Estimate Dashboard

A React-based jewellery gold estimation dashboard with backend and database integration.

**Technologies Used:**
- React.js
- Node.js
- Express.js
- MySQL
- Metals.Dev API
- HTML, CSS and JavaScript

**Features:**
- Interactive dashboard
- Jewellery catalogue with product images
- Gold-rate management
- Live gold-rate fetching through Metals.Dev API
- Admin review and approval of fetched gold rates
- Manual gold-rate entry
- Approved gold rates stored in MySQL
- Gold estimation using approved rates
- Maker-rate management
- Database-backed application data

**How to Run:**

Install backend dependencies:

```bash
npm install
```

Install frontend dependencies:

```bash
npm --prefix client install
```

Configure the `.env` file using `.env.example` and provide the required database credentials and API key.

Start the application:

```bash
npm run dev
```

Open the frontend URL displayed in the terminal.

## Repository Structure

```text
Intern Project 2026/
│
├── Design 01/
│
├── Design 02/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── Design 03/
│   ├── client/
│   ├── server/
│   ├── database/
│   ├── data/
│   ├── assets/
│   ├── package.json
│   └── .env.example
│
└── README.md
```

*Note: The folder structure shown is an overview. Individual project files may vary.*

## Prerequisites

- Node.js (18 or newer recommended)
- npm
- Visual Studio Code
- Internet connection for API-based gold-rate retrieval
- MySQL Server and MySQL Workbench for Design 03

## API Integration

The Metals.Dev API is used for gold-rate retrieval in the applicable designs.

API keys are configured through environment variables on the backend. They should never be exposed in frontend code or committed to GitHub.

## Database

Design 03 uses MySQL for storing and retrieving application data, including approved gold rates and other project records.

Design 02 stores recent estimates in browser localStorage.

## Security

- Do not upload `.env` files.
- Do not expose database passwords or API keys.
- Keep `.env.example` as a configuration template.
- Exclude `node_modules` from version control.

## Project Objective

To develop and explore different interface designs for a jewellery gold estimation system, incorporating web technologies, API integration, database management, and interactive price calculation.

---

**Repository:** Intern Project 2026  
**Project:** Gold Estimate System  
**Category:** Web Application Development  
**Design Versions:** Design 01, Design 02 and Design 03
