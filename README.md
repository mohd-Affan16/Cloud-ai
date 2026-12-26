# Cloud Hybrid AI

Cloud Hybrid AI is a browser-based chat app that lets a user connect their own AI provider API keys, chat with supported models, and manage conversation context. The Node.js/Express server handles Google OAuth, encrypted API-key storage, chat requests, and persistent conversation data.

## Features

- Google OAuth sign-in through Passport.
- API-key management for OpenAI, Google Gemini, Anthropic, Groq, OpenRouter, Together AI, Fireworks AI, Cerebras, Mistral, DeepSeek, and custom OpenAI-compatible endpoints.
- API keys encrypted on the server with AES-256-GCM before being stored in PostgreSQL.
- Chat requests sent through the selected provider using the user's saved key.
- Conversation threads, message priorities, archives, and context compression stored in Neon PostgreSQL.
- Context-window estimation and priority-aware message selection for migration and compression.
- Optional browser folder storage and conversation backup tools.
- Themes and rendered Markdown responses.

## Tech stack

- Node.js and Express
- Passport with Google OAuth 2.0
- Neon PostgreSQL through `@neondatabase/serverless`
- Plain HTML, CSS, and browser JavaScript

## Requirements

- Node.js with npm
- A Neon PostgreSQL database
- Google OAuth credentials with the callback URL configured for your local or deployed app
- API keys for whichever AI providers you want to use

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root. Use `.env.example` as a starting point and add the database and encryption settings:

   ```env
   PORT=3000
   DATABASE_URL=your_neon_postgres_connection_string
   SESSION_SECRET=replace_with_a_long_random_session_secret
   GOOGLE_CLIENT_ID=your_google_oauth_client_id
   GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
   GOOGLE_CALLBACK_URL=http://localhost:3000/auth/google/callback
   API_KEY_ENCRYPTION_SECRET=64_character_hex_value_for_32_random_bytes
   ```

   Generate `API_KEY_ENCRYPTION_SECRET` from 32 random bytes and encode those bytes as 64 hexadecimal characters. Keep `.env` private and do not commit it.

3. Create the database tables by running the SQL in `create-tables.sql` against the Neon database. The server can create conversation tables lazily when its database user has permission to run DDL; applying the SQL explicitly also creates the API-key table and indexes.

4. Start the app:

   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000) and sign in with Google. Add a provider API key in Settings to start chatting.

## Configuration notes

- `GOOGLE_CALLBACK_URL` must exactly match a callback URL registered in the Google OAuth client.
- `DATABASE_URL` is the Neon PostgreSQL connection string used by the server.
- `API_KEY_ENCRYPTION_SECRET` must decode to exactly 32 bytes. The server validates the 64-character hexadecimal form when encrypting or decrypting saved provider keys.
- Provider API keys are entered by users in the app. They are not application-wide environment variables.
- The current server session cookie configuration is defined in `server.js`. Review it for the HTTPS and session-store requirements of your deployment environment.

## Main routes

### Authentication

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/login` | Show the login page |
| `GET` | `/auth/google` | Start Google OAuth |
| `GET` | `/auth/google/callback` | Handle the OAuth callback |
| `GET` | `/auth/me` | Return the current authentication state |
| `GET` | `/auth/logout` | Log out the current session |

### Chat and context

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/chat` | Send a chat request to a provider |
| `POST` | `/api/token-estimate` | Estimate input and context usage |
| `GET` | `/api/threads` | List the signed-in user's threads |
| `GET` | `/api/threads/:threadId` | Read a thread |
| `POST` | `/api/threads/:threadId/messages` | Append a message |
| `PUT` | `/api/threads/:threadId/messages` | Replace thread messages |
| `PATCH` | `/api/threads/:threadId/messages/:messageId` | Update message priority |
| `DELETE` | `/api/threads/:threadId/messages/:messageId` | Delete a message |
| `PUT` | `/api/threads/:threadId/compression` | Save compressed context |
| `GET` | `/api/threads/:threadId/compression` | Read compression metadata |
| `GET` | `/api/archives` | List archived conversations |
| `GET` | `/api/archives/:archiveId` | Read an archived conversation |
| `POST` | `/api/archives/:archiveId/restore` | Restore an archive as a new thread |

### Provider keys

Authenticated API routes support saving, listing, revealing, editing, and deleting provider keys. See `server.js` for request and response shapes.

## Tests

Run the automated test suite with:

```bash
npm test
```

The current suite covers pillar message selection, priority limits, compression/archive atomicity, and cooldown timestamp handling.

## Project layout

- `server.js` — Express server, authentication, API routes, and chat provider requests.
- `index.html`, `login.html`, `public/` — Browser interface and client-side app code.
- `conversationRepository.js` — Persistent thread and archive operations.
- `pillarSelection.js` — Context-aware message selection for the two context actions.
- `tokenManager.js` — Token estimates, context budgets, and provider usage calibration.
- `encryption.js` — AES-256-GCM encryption and decryption for provider API keys.
- `create-tables.sql` — PostgreSQL schema and indexes.
- `test/` — Automated tests.

## Security

- Keep `.env` and all provider credentials out of version control.
- The server encrypts provider API keys before saving them. Protect and back up `API_KEY_ENCRYPTION_SECRET`; changing it without migrating the stored ciphertext makes existing keys undecryptable.
- Keep database credentials and OAuth secrets private.
- Configure HTTPS and an appropriate persistent session store when deploying beyond local development.
