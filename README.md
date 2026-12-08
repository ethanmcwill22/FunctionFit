# Function Fit

**Function Fit** is a self-contained, offline-first workout and holistic nutrition planner built for adults (18+). It runs inside a single `index.html` file with zero external dependencies, no build step, and full local browser persistence (`localStorage`).

## Key Features

- **5-Step Personalized Intake Wizard**: Captures stats, goals, training setup, nutrition preferences, and optional injury/health considerations with automatic Imperial/Metric unit conversion.
- **Deterministic Training Engine**: Builds multi-day splits from an 84-exercise library filtered strictly by equipment access, experience level, and injury safety.
- **Holistic Whole-Food Nutrition & Micronutrient Intelligence**:
  - Anchored in minimally processed foods (*"foods that grew in the ground, grew on a tree, or had a mom and dad; eat less of anything else"*).
  - Prioritizes whole-food red meat and chicken over soy/tofu for omnivores, while automatically moderating red meat in favor of chicken, fish, eggs, and non-soy whole foods if entered lab markers contraindicate red meat.
  - Tracks 10 Tier 1 NASEM micronutrients across a 7-day meal rotation with an auto-generated grocery list.
- **De-Identified Lab Education & Plan Re-Evaluation**: Includes plain-English lab marker education, deterministic plan re-evaluation, automated PHI/identifier blocking, and an optional BYOK Gemini lab interpretation gate.
- **Progress Tracking & Exports**: Hand-rolled inline SVG trend charts, JSON backup export/import, plain-text copy/download, and print-to-PDF styling.

## How to Use

### Option 1: Open Offline (Zero Setup)
1. Download or clone this repository.
2. Double-click `index.html` to open it directly in any modern browser (`file://`). All data stays strictly in your browser's `localStorage`.

### Option 2: Live via GitHub Pages (Sharing with Classmates)
This repository includes `.github/workflows/deploy-pages.yml` (with automatic Pages enablement) and `.nojekyll` for static deployment:

1. Push your repository to GitHub (`main` branch). Make sure the repository is **Public** (GitHub Pages requires a Public repo on free personal accounts).
2. If the first workflow run doesn't enable Pages automatically, open **Settings → Pages** on GitHub and set **Build and deployment → Source** to **GitHub Actions**, then re-run the workflow under the **Actions** tab.
3. After **Deploy Function Fit to GitHub Pages** finishes (~15 seconds), share the generated `https://<your-username>.github.io/<repo-name>/` URL with your classmates.

## Privacy & Educational Disclaimer

- **Privacy**: Your profile, workouts, logs, and optional lab entries never leave your device unless you explicitly choose to paste your own Google Gemini API key (stored locally in your browser) and pass the automated de-identification gate. Never enter names, dates of birth, medical record numbers, or clinician details.
- **Educational Only**: Function Fit provides general fitness and nutrition education only. It is not medical advice, diagnosis, or clinical treatment. Consult a physician or registered dietitian before making changes to exercise, diet, or medical care.

## Contributing & Checks

Every push or pull request to `main` runs `.github/workflows/ci.yml`, verifying:
- `index.html` remains 100% self-contained (zero external script or CSS CDNs).
- Valid inline ES6+ syntax and calculation engine invariants.
- HIPAA de-identification scanner behavior.
