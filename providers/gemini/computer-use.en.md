# Gemini Computer Use Script

[中文](./computer-use.md) | [English](./computer-use.en.md)

## Goal

1. Sign in with a Google account
2. Open AI Studio
3. Create an API key
4. Record the key and recommended models
5. Fill `cc-switch-template.json`

## Preconditions

- A usable Google account
- Email or phone verification available if required
- Human takeover for CAPTCHA or security checks

## Operator Steps

1. Open [https://aistudio.google.com/](https://aistudio.google.com/)
2. Click `Sign in` if not signed in
3. Complete Google login and any secondary verification
4. Open `Get API key` or `API keys`
5. Click `Create API key`
6. If asked for a project, prefer an `auth key`; do not depend on an unrestricted `standard key`, because Google documents these keys as rejected, and dormant unrestricted keys have been blocked since `2026-05-07`. Also verify the type and status of any migrated key
7. Copy the generated key immediately
8. Save it locally as `GEMINI_API_KEY`
9. Record suggested starter models:
   - Prefer a current `Flash` family model that the pricing page explicitly supports on the Free tier; the official Free tier offers free input and output tokens only for limited model access. Gemini 4 is not uniformly free—the pricing page currently marks `Gemini 4 Carbon` and `Gemini 4 Neon` as unavailable on the Free tier—so verify the selected model and call mode row by row
   - The template default remains the previously verified `gemini-2.5-flash`; re-check the official model page before import
10. For `CC Switch`, record the current official Gemini OpenAI compatibility endpoint `https://generativelanguage.googleapis.com/v1beta/openai/` if you use it; if the downstream tool requires full Responses API behavior, validate through a compatible gateway first

## Human Takeover Points

- Google verification
- Account security review
- Region or browser risk checks

## Final Checklist

- API key created successfully
- Creation date recorded
- Current Free tier checked by both model and call mode; other model or paid-tier grounding / Search / Maps rules were not treated as a universal Free-tier quota
- Key type is not an unrestricted `standard key`, and any older key was checked for its current status
