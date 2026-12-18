# DAT Bootcamp is a study platform for the Dental Admission Test

It pairs a Node question engine for Quantitative Reasoning and General Chemistry with a React and Vite practice app. The app runs timed tests, answer review, SM-2 flashcards, and a Claude tutor.

## Run it

Question engine, from `question-engine`:

```bash
cd question-engine
node quant/build.js
node chem/build.js
```

`node quant/build.js` writes Quantitative Reasoning questions. `node chem/build.js` writes General Chemistry questions. See [`question-engine/README.md`](question-engine/README.md).

Web app, from `webapp`:

```bash
cd webapp
npm run dev
open index.html
```

`npm run dev` starts the Vite dev server on port 5180. `open index.html` opens the app directly in a browser. See [`webapp/README.md`](webapp/README.md).

## Layout

```
dat-bootcamp/
├── question-engine/           # Parametric question generator (Node.js)
│   ├── core/                  # Shared randomization and utilities
│   ├── quant/                 # Quantitative Reasoning questions
│   ├── chem/                  # General Chemistry questions
│   ├── examples/              # Sample question outputs
│   └── README.md
├── webapp/                    # Study platform (React + Vite)
│   ├── index.html
│   ├── src/
│   ├── assets/
│   └── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SETUP.md
│   └── DEVELOPMENT.md
└── LICENSE
```

## Question engine

Quantitative Reasoning covers algebra, geometry, data analysis, and logic. Items are parametric: sampled parameters produce new variants, with difficulty scaling and solver-verified answers.

General Chemistry covers stoichiometry, equilibrium, kinetics, and thermodynamics. It includes reaction balancing and prediction from molecular data, and feedback tied to common errors.

## Practice app

Timed practice tests follow the DAT section format. The app also runs section drills, answer review with explanations, and stats by question type, difficulty, and time.

Flashcards use the SM-2 schedule, with custom decks for weak areas and review drawn from practice results. The tutor uses Claude for explanations, weak-concept notes, and study recommendations.

Local setup is in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

## Speed

QR generation is about 50-100ms per question. The Vite build is about 200KB gzipped.

## Tests

```bash
cd question-engine
npm test
node chem/selftest.mjs

cd ../webapp
npm run test
```

`npm test` runs the question generator tests. `node chem/selftest.mjs` runs the chemistry self-test. `npm run test` runs the web app tests.

## License

MIT
