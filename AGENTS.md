# AGENTS.md

## Product

This project is Version 1 of an AI-guided questionnaire app for Canadian benefits/forms.

## Version 1 scope

The app must allow the user to:

- Select a benefit/form type
- Answer fixed/config-driven guided questions
- Get LLM explanations for confusing questions
- Use rule-based checks to identify missing required information
- See a required document checklist, but with no upload
- Generate a draft explanation/cover letter using the LLM
- See a final application readiness summary

## Out of scope for Version 1

Do not implement:

- Document upload
- OCR
- Document extraction
- PDF generation
- Form auto-fill
- Government submission
- Reminders
- Payments
- Full authentication
- Complex workflow engine

## Tech stack

- Next.js App Router
- React
- TypeScript
- Next.js Route Handlers for backend APIs
- Simple in-memory/mock data store for V1
- OpenAI integration behind a service layer
- Mock fallback if OPENAI_API_KEY is missing

## LLM usage rules

Use LLM only for:

- Explaining questions in simple language
- Giving user-friendly guidance
- Generating draft explanation/cover letter
- Generating friendly wording for readiness summary

Do not use LLM for:

- Generating the core question set
- Deciding eligibility
- Deciding required documents
- Deciding missing required fields
- Final readiness logic

Those must be fixed/config-driven and rule-based.

## Engineering expectations

- Keep business rules separate from UI
- Keep LLM calls behind `src/lib/llmService.ts`
- Keep questions in config files
- Keep required document rules in config/rule files
- Use TypeScript types/interfaces
- Keep implementation simple
- Prefer working vertical slices over big-bang implementation
- Add loading and error states for LLM calls
- Run lint/type-check/build after changes if scripts exist

## Backend implementation

Use Next.js server-side capabilities to implement backend behavior.

You may use Server Actions or Route Handlers where appropriate.

Do not define unnecessary REST-style APIs unless needed.

Backend responsibilities:

- Create and manage mock applications
- Store user answers in mock/in-memory storage
- Run rule-based readiness checks
- Determine missing required information
- Determine required document checklist
- Call LLM from the server only
- Generate draft explanation/cover letter
- Generate friendly readiness summary

Important:

- Do not expose `OPENAI_API_KEY` to the browser.
- Keep business logic out of React components.
- Keep rules in config/lib files.
- Keep LLM calls behind a service abstraction such as `src/lib/llmService.ts`.