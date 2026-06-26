# Development Guide

## Contributing

### Code Style

- **JavaScript:** ES6+, no type annotations required
- **Naming:** camelCase for functions/variables, PascalCase for classes
- **Comments:** Only for non-obvious logic or complex algorithms
- **Tests:** Required for new question archetypes

### Git Workflow

```bash
git checkout -b feature/your-feature
# make changes
git commit -m "Add feature: clear, concise summary"
git push origin feature/your-feature
# open pull request
```

Commit messages:

- Imperative mood ("Add" not "Added")
- 50-char title, 72-char body lines
- Reference issues: "Fix #123"

## Question Engine Development

### Adding a New Question Archetype

1. **Implement the archetype** in the appropriate module:

```javascript
// question-engine/quant/archetypes.js

export function linearEquation(rng) {
  const a = rng.nextInt(1, 10);
  const b = rng.nextInt(-10, 10);
  const x = rng.nextInt(1, 20);
  const result = a * x + b;
  
  return {
    stem: `Solve for x: ${a}x + ${b} = ${result}`,
    correctAnswer: String(x),
    options: generateOptions(x, rng),
    explanation: `Subtract ${b} from both sides, then divide by ${a}.`
  }
}
```

2. **Add the solver** (if answer calculation is non-trivial):

```javascript
function solveLinearEquation(a, b, result) {
  return (result - b) / a;
}
```

3. **Export from build.js:**

```javascript
// question-engine/quant/build.js
import { linearEquation } from './archetypes.js'

export { linearEquation }
```

4. **Test it:**

```javascript
// question-engine/quant/test.js
import { linearEquation } from './archetypes.js'
import RNG from '../core/rng.js'

const rng = new RNG(12345);
const q = linearEquation(rng);
console.assert(q.correctAnswer === '5', 'Answer should be 5');
```

5. **Run tests:**

```bash
npm test
```

### RNG (Random Number Generator)

Always use the seeded RNG in `core/rng.js`:

```javascript
import RNG from '../core/rng.js'

const rng = new RNG(seed);  // deterministic
const num = rng.nextInt(1, 100);
const float = rng.nextFloat();
const choice = rng.choose(['A', 'B', 'C', 'D']);
```

**Why seeded?** Same seed always produces the same question. This enables:
- Reproducible practice tests
- Answer verification
- Student history tracking

### Option Generation

Use `core/options.js` to generate distractors:

```javascript
import { generateOptions } from '../core/options.js'

const correctAnswer = 42;
const options = generateOptions(correctAnswer, rng, {
  wrongByOne: true,     // include +/- 1
  wrongByFactor: true,  // include half, double
  random: 2             // 2 random numbers
});
// Output: [40, 21, 42, 85] (shuffled, correct answer mixed in)
```

### Testing Archetypes

Run the self-test:

```bash
cd question-engine/chem
node selftest.mjs
```

For custom tests:

```bash
cd question-engine
npm test -- --verbose
```

## Web App Development

### Project Structure

```
webapp/
├── index.html         # Entry point
├── src/ (if available)
│   ├── App.jsx
│   ├── components/
│   ├── hooks/
│   └── utils/
└── public/
```

### Running the Dev Server

```bash
cd webapp
npm run dev
```

HMR (hot module reload) enabled — changes auto-refresh.

### Building for Production

```bash
npm run build
npm run preview  # test production build locally
```

Output: `dist/` (ready to deploy).

### Integrating New Questions

In your React component:

```javascript
import { generateQR } from '../question-engine/quant/build.js'
import RNG from '../question-engine/core/rng.js'

function QuestionCard() {
  const rng = new RNG(Math.random() * 1e9); // or deterministic seed
  const question = generateQR({
    difficulty: 'medium',
    category: 'algebra',
    rng
  });
  
  return (
    <div>
      <p>{question.stem}</p>
      <ul>
        {question.options.map((opt, i) => (
          <li key={i}>{opt}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Debugging

**Browser DevTools:**

```javascript
// In browser console:
import { generateQR } from '/path/to/question-engine/build.js'
const q = generateQR({seed: 123});
console.log(q);
```

**Node.js:**

```bash
node --inspect webapp/dev-server.js
# Opens chrome://inspect for debugging
```

## Testing

### Question Generator

```bash
cd question-engine
npm test
```

### Integration Tests

```bash
# Generate question from CLI, verify in browser
node quant/build.js > /tmp/question.json
# Copy JSON, paste into browser console, verify display
```

### Performance Profiling

```bash
cd question-engine
time node quant/build.js  # measure generation speed
```

Target: <50ms per question.

## Performance Optimization

### Question Generation

- Use seeded RNG to avoid repeated computation
- Pre-compute expensive values (chemistry constants)
- Cache archetype functions if they're called frequently

### Web App

- Code splitting by section (QR, Chem, etc.)
- Lazy load question engine
- Cache localStorage strategically

### Profiling

```bash
cd webapp
npm run build -- --analyze  # webpack analyzer (if using webpack)
npm run preview -- --open    # test production build
```

## Deployment

### Staging

```bash
# Test build locally
cd webapp
npm run build
npm run preview
```

### Production

**Vercel (recommended):**

```bash
npm i -g vercel
vercel --prod
```

**GitHub Pages:**

```bash
# In package.json:
"homepage": "https://username.github.io/dat-bootcamp",
"scripts": {
  "deploy": "npm run build && gh-pages -d dist"
}

npm run deploy
```

**Custom Server:**

```bash
# Build
npm run build

# Upload dist/ to your server
scp -r dist/* user@server:/var/www/dat-bootcamp/
```

## Troubleshooting

### "Cannot find module" errors

Check import paths — they're relative to the file importing:

```javascript
// ❌ Wrong:
import { generateQR } from 'question-engine/quant/build.js'

// ✓ Correct:
import { generateQR } from '../question-engine/quant/build.js'
```

### RNG not deterministic

Ensure you're using the same seed:

```javascript
// ❌ Random (different each time):
const rng = new RNG(Math.random() * 1e9);

// ✓ Deterministic (same each time):
const rng = new RNG(12345);
```

### Performance degradation

Check for unnecessary re-renders:

```javascript
// Use React.memo to prevent unnecessary renders
export const QuestionCard = React.memo(({ question }) => {
  return <div>{question.stem}</div>;
});
```

### Build failures

Clear caches:

```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
npm run build
```

## Code Review Checklist

- [ ] Tests pass (`npm test`)
- [ ] Build passes (`npm run build`)
- [ ] No console errors or warnings
- [ ] Code follows style guide
- [ ] Comments explain non-obvious logic
- [ ] Commit message is clear
- [ ] PR description summarizes changes

## Resources

- [Vite Docs](https://vitejs.dev)
- [React Docs](https://react.dev)
- [Node.js Crypto (for RNG reference)](https://nodejs.org/api/crypto.html)

## Questions?

Open an issue or contact the maintainers.
