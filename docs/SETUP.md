# Setup Guide

## Prerequisites

- **Node.js 18+**
- **npm 9+** (or yarn/pnpm)
- A modern browser (Chrome, Firefox, Safari, Edge)

## Local Development

### 1. Clone the Repository

```bash
git clone https://github.com/arya51-ai/dat-bootcamp.git
cd dat-bootcamp
```

### 2. Install Dependencies

```bash
# Question Engine
cd question-engine
npm install

# Web App (if building from source)
cd ../webapp
npm install

# Return to root
cd ..
```

### 3. Run Locally

#### Option A: Web App Only (Recommended for Testing)

```bash
cd webapp
npm run dev
```

Opens at `http://localhost:5180` (or port shown in terminal).

#### Option B: Full Development Stack

```bash
# Terminal 1: Question Engine (watch mode, if available)
cd question-engine
npm run dev

# Terminal 2: Web App
cd webapp
npm run dev
```

#### Option C: Generate Questions Directly

```bash
cd question-engine
node quant/build.js    # Generates QR questions to console
node chem/build.js     # Generates chemistry questions to console
```

## Project Structure

```
dat-bootcamp/
├── question-engine/
│   ├── package.json
│   ├── core/
│   ├── quant/
│   ├── chem/
│   ├── examples/
│   └── README.md
│
├── webapp/
│   ├── package.json (if source available)
│   ├── index.html
│   ├── src/ (if source available)
│   └── README.md
│
└── docs/
    ├── SETUP.md (this file)
    ├── ARCHITECTURE.md
    └── DEVELOPMENT.md
```

## Configuration

### Web App Environment

Create `webapp/.env.local` (optional):

```bash
VITE_QUESTION_ENGINE_PATH=../question-engine
VITE_API_URL=http://localhost:3000  # if using a backend
```

### Question Engine Configuration

Edit `question-engine/core/options.js` to customize:

- Difficulty scaling
- Option generation strategy
- RNG seed behavior

## Troubleshooting

### "Module not found" errors

Ensure all dependencies are installed:

```bash
npm install --legacy-peer-deps  # if peer dependency conflicts
```

### Questions not generating

Check that you're in the `question-engine` directory:

```bash
cd question-engine
node quant/build.js
```

### Web app won't start

Clear cache and reinstall:

```bash
cd webapp
rm -rf node_modules package-lock.json
npm install
npm run dev
```

## Testing

### Question Generator Tests

```bash
cd question-engine
npm test
```

### Web App Tests (if available)

```bash
cd webapp
npm test
```

### Manual Testing

1. Start the web app (`npm run dev`)
2. Select a section (QR, Chemistry)
3. Take a practice test
4. Verify answers match question engine output
5. Check that scores are calculated correctly

## Building for Production

### Question Engine

No build step needed — it's a Node.js module.

### Web App

```bash
cd webapp
npm run build
```

Output: `dist/` directory (ready to deploy).

Deploy to Vercel, Netlify, GitHub Pages, or your own server.

```bash
# Deploy to Vercel
npm install -g vercel
vercel
```

## Next Steps

- See [`DEVELOPMENT.md`](DEVELOPMENT.md) for contributing guidelines
- See [`ARCHITECTURE.md`](ARCHITECTURE.md) for system design
- See `question-engine/README.md` for question generation details
- See `webapp/README.md` for app development details
