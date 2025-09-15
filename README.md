# Radar Plot of Opportunity — Interactive Visual

This project is an interactive radar (polar) chart for 10 domains of physical health/well-being on a 0–10 scale. Closer to center is worse (0), farther is better (10). A greater area within the plot points suggests a greater capacity and stress tolerance.

**Domains:** Sleep Hygiene, Occupational Satisfaction, Family/Community Support, Socioeconomic Status, Strength, Endurance, Flexibility, Joint Mobility, Diet Quality, Hydration.

## Local use
Just open `index.html` in your browser. No server required.

## Publish to GitHub Pages
1. Create a new repo (e.g., `radar-op-web`) and add these files.
2. Push to GitHub (default branch: `main`).
3. In GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** and **/ (root)**
4. Your site will appear at the Pages URL shown on that screen.

## Optional
- Add a custom domain in **Settings → Pages → Custom domain**.
- If you prefer a backend or want saved profiles, wrap this UI in a tiny Python/Flask or FastAPI service.
