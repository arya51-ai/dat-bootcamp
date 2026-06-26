# DAT Bootcamp Architecture

## System Overview

DAT Bootcamp is a decoupled system with a parametric question generation backend and a React/Vite frontend.

```
┌─────────────────────────────────────────────────┐
│              Web App (React + Vite)             │
│  - Practice tests, flashcards, analytics        │
│  - Runs in browser or Node.js                   │
└──────────────────┬──────────────────────────────┘
                   │ calls
                   ▼
┌─────────────────────────────────────────────────┐
│     Question Engine (Node.js modules)           │
│  - Parametric QR & Chemistry generators         │
│  - Deterministic randomization (seeded)         │
│  - Solver-verified answers                      │
└─────────────────────────────────────────────────┘
```

## Question Engine Design

### Modular Structure

- **`core/`** — Shared utilities
  - `rng.js` — Seeded random number generator (ensures reproducibility)
  - `options.js` — Question option generation and balancing

- **`quant/`** — Quantitative Reasoning
  - `archetypes.js` — Question templates (algebra, geometry, logic, data)
  - `build.js` — Generator entry point

- **`chem/`** — General Chemistry
  - `archetypes.js` — Question templates (stoichiometry, kinetics, equilibrium)
  - `data.js` — Chemical data (atomic weights, constants)
  - `build.js` — Generator entry point

### Generation Pipeline

```
Seed (user ID + question ID)
    ↓
RNG seeding (rng.js)
    ↓
Archetype selection (quant/archetypes.js or chem/archetypes.js)
    ↓
Parameter randomization (seeded RNG)
    ↓
Answer computation (solver)
    ↓
Distractor generation (common errors, algebraic variants)
    ↓
Output: { stem, options, answer, explanation }
```

**Key property:** Same seed always produces the same question. Enables:
- Reproducible tests
- Answer verification
- Performance analytics (which specific question variant did the student see?)

## Web App Design

### Tech Stack

- **Framework:** React 18+
- **Build:** Vite
- **Styling:** CSS (custom or Tailwind)
- **State:** React hooks
- **Storage:** LocalStorage (for offline support)

### Component Architecture

```
App/
├── Home
│   ├── StartTest
│   ├── ContinueTest
│   └── Analytics
├── Test
│   ├── Question
│   ├── Timer
│   ├── ProgressBar
│   └── Navigation
├── Review
│   ├── AnswerFeedback
│   ├── Explanation
│   └── ComparisonToAnswer
└── Flashcards
    ├── Deck
    ├── Card
    └── ReviewStats
```

### Data Flow

1. **Test Start** → User selects options (sections, difficulty, time limit)
2. **Question Load** → Call `question-engine` to generate questions with seed
3. **Answer Submit** → Store answer + timestamp locally
4. **Test Complete** → Calculate score, analyze performance
5. **Review** → Fetch explanations, track weak areas
6. **Flashcards** → Generate deck from weak answers, schedule reviews

### Local Storage Schema

```javascript
{
  sessions: [
    {
      id: "test-2024-06-26-001",
      type: "timed_practice" | "section_drill",
      sections: ["QR", "Chem"],
      timeLimit: 60, // minutes
      startTime: ISO8601,
      endTime: ISO8601,
      answers: [
        { questionId: "QR-001", seed: 12345, answer: "B", time: 45 }
      ]
    }
  ],
  flashcards: [
    {
      deckId: "weak-QR-2024-06",
      cards: [
        { id: "QR-001", question: {...}, dueDate: ISO8601, interval: 3, easeFactor: 2.5 }
      ]
    }
  ]
}
```

## Integration Points

### Question Engine ↔ Web App

**Question Generation:**
```javascript
import { generateQR, generateChem } from '../question-engine'

const question = generateQR({
  difficulty: 'medium',
  seed: 12345,
  category: 'algebra'
})
// Returns: { id, stem, options, correctAnswer, explanation, difficultyEstimate }
```

**Answer Verification:**
```javascript
const isCorrect = (answer === question.correctAnswer)
```

## Performance Considerations

### Question Generation

- **Seeded RNG ensures O(1) generation** — no iteration, caching, or lookup tables
- **Solver runs at build time** — client-side verification is instant
- **Parametric → infinite practice** — no question pool depletion

### Web App

- **Vite for fast HMR** — development feedback <100ms
- **LocalStorage for offline** — no network required after first load
- **Code splitting** — question engine imported on-demand

## Extensibility

### Adding a New Question Type

1. Create a new archetype in `question-engine/{section}/archetypes.js`
2. Add solver logic if needed
3. Export from `build.js`
4. Update web app to call it

### Adding a New Section (e.g., Perceptual Ability)

1. Create `question-engine/pa/` directory
2. Implement `archetypes.js` and `data.js`
3. Integrate into web app

### Adding a Feature (e.g., Adaptive Testing)

1. Extend `sessions` schema in LocalStorage
2. Modify test logic to use performance history
3. Update question selection algorithm

## Testing

### Unit Tests

- **Question Generator:** Verify archetype functions produce valid questions
- **RNG:** Verify seeding produces reproducible sequences
- **Answer Solver:** Verify computed answers match hand-verified solutions

### Integration Tests

- **End-to-end test:** Generate question → answer → verify → store
- **Web app:** Load question → submit answer → check score

### Regression Tests

- Run full test suite on every generation algorithm change
- Maintain a corpus of hand-verified questions for comparison

## Deployment

### Development

```bash
cd question-engine && npm run dev
cd webapp && npm run dev
```

### Production

- **Question Engine:** Bundled as ESM module into web app
- **Web App:** Built with Vite, deployed as static site (Vercel, Netlify, GitHub Pages)
- **No backend required** — all logic runs client-side

## Known Limitations

- Question generation limited to what's been implemented (no general LLM)
- No network sync (single device only, currently)
- No real-time collaboration
- Chemistry solver limited to archetypes defined in `chem/data.js`

## Future Architecture

- **Backend API** — centralized question server, user accounts, analytics
- **Microservices** — separate endpoints for each question type
- **ML ranking** — predict next best question based on performance
