# eleva-showcase
Public overview of Eleva, an AI-powered interview preparation platform. Source code is private and available on request.
# Eleva

**Elevate your interview game with AI.**

Eleva is a full-stack, AI-powered interview preparation platform. It analyzes your resume, runs realistic mock interviews tailored to your profile, gives structured feedback on every answer, and builds a personalized roadmap to close your skill gaps.

> The source code for Eleva is private. A live walkthrough or code review is available on request.

---

## Features

- **Dashboard**: a single view of your progress, recent sessions, and next steps.
- **Resume analysis**: upload a resume and get it parsed, scored, and analyzed for strengths and gaps. Semantic matching uses vector embeddings.
- **Mock interviews**: AI-driven interview sessions generated from your resume and target role.
- **Feedback**: detailed, per-answer evaluation covering clarity, relevance, and depth, with suggestions for improvement.
- **Interview history**: review past sessions and track improvement over time.
- **Learning roadmap**: a personalized plan built from your weak areas, with focused topics to study.
- **PDF reports**: export a full summary of your performance to share or keep.
- **Secure authentication**: JWT-based login and protected routes.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | FastAPI (Python) |
| Database | PostgreSQL with Alembic migrations |
| Vector search | ChromaDB (embeddings for semantic resume matching) |
| AI | Google Gemini and OpenAI |
| Auth | JWT |

## Architecture
