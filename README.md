# DropStop — AI-Based Student Dropout Prediction & Counselling System

**Smart India Hackathon 2025 | Team SHE-Novators007**

DropStop is an AI-powered student dropout prediction and counselling concept designed to identify students who may be at risk of leaving their education and help institutions intervene early.

## Problem Statement

- **Problem Statement ID:** SIH25102
- **Problem:** AI-Based Drop-out Prediction and Counselling System
- **Theme:** Smart Automation
- **Category:** Software
- **Team ID:** 107255
- **Team Name:** SHE-Novators007

## Overview

DropStop analyses student information such as attendance, test scores and fee-related data to identify possible dropout risk. It combines rule-based checks with machine-learning models and presents the results through a dashboard so that faculty and counsellors can take timely action.

The system is intended to support human decision-making—not replace teachers or counsellors.

## Key Features

- **Dropout risk prediction:** Uses student attendance, academic performance and fee-related information to flag students who may need support.
- **Risk explainability:** Highlights possible contributing factors, such as low attendance or a decline in subject scores.
- **Risk dashboard:** Displays student profiles, a ranked risk list and trend visualisations.
- **Automated alerts:** Supports email notifications to parents and faculty.
- **Counselling support:** Provides a counselling interface for guidance, case management and scheduling.
- **Feedback loop:** Allows counsellors to record intervention outcomes so the system can be reviewed and improved.

## How It Works

1. **Upload data:** Student records are provided through CSV or Excel files. The proposed inputs include attendance, marks and fee-related information.
2. **Clean and combine:** Data is cleaned and processed using Pandas.
3. **Analyse risk:** Rule-based checks and machine-learning models estimate dropout risk.
4. **Explain the result:** The system surfaces factors that may have contributed to a student's risk level.
5. **Notify and support:** Relevant alerts can be sent to parents or faculty, and counsellors can plan interventions.
6. **Record outcomes:** Counsellors log outcomes to support monitoring and future improvement.

## Proposed Technology Stack

The SIH submission describes the following technologies and components:

| Area | Technologies / Components |
|---|---|
| Programming | Python, HTML, CSS, JavaScript |
| Backend | Flask |
| Frontend | React / Bootstrap |
| Data processing | Pandas |
| Machine learning | Rule-based checks and ML models |
| Database | MySQL (production), SQLite |
| Visualisation | Plotly |
| Email notifications | SendGrid, Flask-Mail |
| Security | JWT, SSL |
| Deployment | Docker, cloud server |
| Data input | Student CSV / Excel files |

*Note: This stack is based on the SIH idea submission. Check the actual source code and deployment configuration before treating every item as implemented.*

## Feasibility, Privacy and Fairness

The proposal recognises challenges such as incomplete student data, privacy concerns, false alerts, counsellor adoption, bias and scalability. Suggested safeguards include:

- Data cleaning and ETL validation.
- Consent and role-based access.
- Explainable predictions with human override.
- Fairness metrics and ongoing monitoring.
- A modular, containerised architecture.
- Training and adoption support for users.

Student information is sensitive. Any real deployment should use appropriate consent, access controls, secure storage and institutional data-protection practices.

## Expected Impact

- **Students:** Earlier support, reduced stress and better retention.
- **Parents:** Earlier awareness and improved ability to support students.
- **Institutions:** Better student retention, more stable operations and improved reputation.
- **Social impact:** More inclusive support and improved student well-being.
- **Economic impact:** Reduced losses associated with student dropout and improved workforce readiness.
- **Environmental impact:** More efficient use of institutional resources.

## Repository Structure

A suggested structure for organising the project repository:

```text
DropStop/
├── frontend/             # React or HTML/CSS/JS user interface
├── backend/              # Flask application and API routes
├── data/                 # Sample or synthetic data only
├── models/               # Model training and prediction code
├── notebooks/            # Experiments and analysis
├── docs/                 # Project documentation and screenshots
├── requirements.txt      # Python dependencies
└── README.md
```

Adjust this structure to match the files that actually exist in your repository. Do not upload real student records, credentials, API keys or other confidential information.

## Setup and Run

The SIH submission describes the technology stack and workflow, but does not include the exact source-code commands, dependency versions or environment configuration. Add the verified setup steps here once the project code is in the repository.

A complete setup section should document:

1. Required software and versions.
2. How to install backend dependencies.
3. How to configure environment variables (use a `.env.example`, never commit real secrets).
4. How to configure the database.
5. How to start the Flask backend.
6. How to install and start the frontend.
7. How to run tests, if available.

## Team

**SHE-Novators007**  
Smart India Hackathon 2025  
Team ID: **107255**

## Project Note

This README documents the concept and technical approach described in the team's SIH submission. Features, technologies and setup instructions should be updated to reflect the actual implementation in this repository.
