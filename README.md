# AI Math Calculator

A maths solver that accepts typed problems, voice or a visual equation builder, and shows the solution steps.

## Features

- Text, voice and equation-builder input
- Solves with Wolfram Alpha when a key is set
- History and quick stats
- Colour themes with light and dark modes

## Built with

Next.js 14, React 18, TypeScript, Tailwind CSS, Wolfram Alpha

## Getting started

```bash
git clone https://github.com/kunal-shetty/AI-Calculator.git
cd AI-Calculator
pnpm install
```

Create `.env.local` with the variables below. Then start the app:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

| Variable | Purpose |
| --- | --- |
| `WOLFRAM_ALPHA_API_KEY` | Wolfram Alpha app ID (optional) |

## Project structure

| Path | Contents |
| --- | --- |
| `app/api/solve` | Solver route |
| `app/api/wolfram` | Wolfram Alpha route |
| `components/equation-builder.tsx` | Equation builder |
| `components/voice-input.tsx` | Voice input |

## Current limits

- Image upload is a placeholder: it returns a sample problem instead of reading the picture.
- Without a Wolfram Alpha key, only basic built-in solutions are available.
