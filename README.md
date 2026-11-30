# DrugDiscov (front end)

DrugDiscov is the web front end for a drug-property prediction tool: a researcher signs in, creates a project around a target and a set of candidate molecules, and reads a report on a compound's physicochemical properties, drug-likeness, ADMET predictions and toxicity. It was built in March and April 2025 as part of a team project (Drug Testing AI).

This repository contains the user interface. The pages run on sample data, and the prediction models are a separate part of the project.

## What's in the app

- Landing page with sign-in (email or Google)
- Dashboard and project list
- New project form: name, target protein, status, therapeutic area, collaborators, and desired molecule properties (solubility, binding affinity, toxicity, bioavailability)
- Molecule generator and molecule optimization pages, which take a SMILES string and options and show an example result
- Molecule preview page with a property summary
- Project report, split into sections: executive summary, physicochemical properties, drug-likeness (QED, Lipinski violations), ADMET predictions, toxicity profile, target prediction, drug interactions and synthetic accessibility
- Profile, settings and analytics pages

## How it's put together

Each page lives in `src/pages/` and keeps its sample data in a local array. The report page looks up its data by the `projectId` route parameter and passes each part to a dedicated component in `src/components/ProjectReport/`. The shape of that data is defined in `src/components/ProjectReport/types.ts`, which acts as the contract for the prediction API: the sample arrays can be replaced with fetched data without changing the report components.

## Stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix UI), React Router, TanStack Query, lucide-react icons.

## Running it locally

Requires Node.js.

```bash
npm install
npm run dev      # http://localhost:8080
npm run build    # build to dist/
npm run lint
```

No environment variables are needed.

## Project structure

```text
src/
  App.tsx                     routes
  pages/                      one file per screen (Dashboard, NewProject, MoleculeGenerator,
                              MoleculeOptimization, MoleculePreview, ProjectReport, ...)
  components/
    ProjectReport/            report sections and types.ts (report data model)
    LoginForm, Navbar, Sidebar, Footer, EditProfileModal
    ui/                       shadcn/ui components
public/                       images and favicon
```

## Next steps

- Connect the report and molecule pages to the prediction models' API.
- Add authentication and saved projects.
- Add 3D molecule rendering on the preview page.
- Add automated tests.
