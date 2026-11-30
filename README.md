# Sara chat UI (Vercel)

1. Is folder ko GitHub repo mein daalo (ya `vercel` CLI se deploy karo).
2. Vercel mein project import karo (Framework: **Other**, build command / output directory khaali).
3. Settings -> Environment Variables -> `INCEPTION_API_KEY` = tumhari API key. Save karke **Redeploy** karo.
4. Optional: `MODEL`, `BASE_URL`.

- Prompt `api/chat.js` ke andar hard-coded hai (badalna ho to `SYSTEM_PROMPT` edit karo).
- API key browser mein kabhi nahi aati, sirf server (`/api/chat`) use karta hai.
- Local test: `npx vercel dev` (`.env.local` mein `INCEPTION_API_KEY` rakho).
