# handy_id
To build a webbased application that renders ID-like designs given one shot inspirations and floor plan


Goal: Build a working full-stack interior design app with a Next.js frontend and API routes backend. The end result should be a running app at http://localhost:3000 where users can upload a floor plan image and inspiration photos, receive AI-generated room renders matching their chosen theme, and walk through results with a guided tour. Auth is handled by Clerk, image generation by Gemini Flash, and floor plan parsing by Claude Vision.
Create a team of 3 teammates using Sonnet:

Backend Dev — Build the API routes in src/app/api/. Create three routes: /api/parse (accepts floor plan + inspiration images, calls Claude Vision, returns room layout JSON + theme descriptors), /api/generate (accepts layout JSON + theme descriptors, constructs 5-component prompt, calls Gemini Flash, returns image URLs), and /api/projects (CRUD for saving user projects to Supabase). When done, message Frontend Dev with the API contracts.
Frontend Dev — Build the React UI in src/components/. Wait for Backend Dev's API contracts, then wire up the following views: UploadView (floor plan + inspiration image dropzone), ResultsView (generated room renders per room displayed in a grid), and WalkthroughView (Shepherd.js guided tour over the results). Clerk auth gates all views — unauthenticated users see a landing page only.
QA — Write tests in tests/. Start with unit test scaffolding for the prompt constructor logic, then add integration tests for each API route once Backend and Frontend are done. Verify Clerk auth redirects work correctly on protected routes.

Final deliverables:

A running app at http://localhost:3000
tests/report.md — pass/fail test results
docs/build-summary.md — what was built, key decisions, API contracts, and how to run it

