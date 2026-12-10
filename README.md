# Applied Intelligence — Business ML Platform

A dark, responsive business-focused machine learning platform. It is presented as a professional product experience rather than a student or university website. The public-facing interface does not display a subject name, course code, university, department, class, semester or student profile.

## Run locally

Requirements: Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

Vite writes the production website to `dist/`.

## Deploy to GitHub and Vercel

1. Extract the ZIP.
2. Create a GitHub repository and upload the contents of the `applied-intelligence-studio` folder (not the ZIP itself).
3. In Vercel, select **Add New → Project** and import that repository.
4. Select **Vite** as the framework preset.
5. Build command: `npm run build`; output directory: `dist`.
6. Deploy. The included `vercel.json` provides SPA fallback configuration.

## Platform experience

- 19 machine-learning topics grouped by foundations, supervised learning, unsupervised learning and integrated applications.
- Nested topic navigation: overview, customer problem, mathematics, interactive lab, evaluation and limitations.
- Business lifecycle framing: What, Why, Where, When, How and measurable Impact.
- Industry examples for retail/e-commerce, banking/finance, manufacturing and subscription services.
- 2D scatter, cluster and projection demonstrations plus a rotatable 3D feature-space visualization.
- Data inspection, preprocessing, feature engineering, what-if analysis and business application demos.
- Responsive dark interface for desktop and mobile.

## Scientific honesty and current limitations

This is an interactive educational/business-concept prototype, not a production ML service. Some demonstrations use toy values, transparent rules or illustrative calculations rather than trained models. The website labels these limitations in context. The 3D view is an exploratory feature-space illustration, not a trained 3D clustering result. Do not present illustrative values as measured company outcomes. For a production-grade competition submission, add trained models, documented datasets, held-out evaluation, reproducible metrics, more simulations and documented validation.

## Data and privacy

Built-in values are synthetic and illustrative. Never upload confidential customer, banking, medical or personal data. Check dataset licenses and terms before reuse.

## AI assistance disclosure

AI assistance was used to scaffold and refine the interface and educational demonstrations. Review, test, customize and understand the code before presenting or submitting it.
