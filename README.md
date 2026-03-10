# Folio Backend

Serverless API proxy for the Ask Folio AI assistant. Securely routes requests to the Google Gemini API without exposing the API key on the client.

## Setup

1. Clone this repo
2. Create a `.env` file with your Gemini API key:
   ```
   GEMINI_API_KEY=your_key_here
   ```
3. Deploy to Vercel:
   ```bash
   npm i -g vercel
   vercel
   ```
4. In the Vercel Dashboard, add `GEMINI_API_KEY` as an environment variable.

## API

### `POST /api/chat`

**Request body:**
```json
{
  "message": "Tell me about Saiprasaad's experience",
  "context": "Portfolio text content..."
}
```

**Response:**
```json
{
  "reply": "AI-generated response..."
}
```
