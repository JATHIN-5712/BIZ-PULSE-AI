# BIZ PULSE | AI Branding Suite
**Minimum Viable Product (MVP)**

## Overview
**BIZ PULSE** is a single-file web application designed to empower small business owners in India with AI-driven branding strategies. It simulates the power of Gemini and Imagen 3 to generate instant value propositions, marketing plans, and logo concepts.

## Features
-   **AI Strategy Engine**: Generates 3rd-Gen Value Propositions and 1-Week Social Media Plans tailored to the business niche.
-   **Visual Branding**: Displays AI-generated logo concepts (Imagen 3 simulation).
-   **Business Health Score**: Analyzes mock inventory logic to provide a health score (0-100) with a **dynamic color-coded progress bar**:
    -   🟢 **Green (80-100)**: Stable Growth
    -   🟡 **Yellow (50-79)**: Room for Optimization
    -   🔴 **Red (<50)**: Immediate Attention Needed
-   **Structured Data Output**: Displays raw JSON output for debugging and integration verification.

## Tech Stack
-   **Frontend**: HTML5, JavaScript (Vanilla ES6+)
-   **Styling**: Tailwind CSS (via CDN)
-   **Deployment**: Docker, Nginx, Cloud Run compatible

## How to Run

### Option 1: Local Execution
Simply double-click `index.html` to open it in any modern web browser (Chrome, Edge, etc.).

### Option 2: Docker / Cloud Run
The project includes a `Dockerfile` for serving the static application via Nginx.

1.  **Build the Image**:
    ```bash
    docker build -t biz-pulse .
    ```

2.  **Run Container**:
    ```bash
    docker run -p 8080:80 biz-pulse
    ```
    Access at `http://localhost:8080`.

## System Instructions / Persona
This MVP operates under the persona of a **Senior AI Product Engineer & Brand Strategist**. It is specifically tuned for the Indian small business market, understanding local nuances and digital trends.

---
*Built for the AI Prototyping Sandbox.*
