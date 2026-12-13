# Vercel AI Gateway Computer Use Script

[中文](./computer-use.md) | [English](./computer-use.en.md)

## Operator Steps

1. Open [https://vercel.com/docs/ai-gateway](https://vercel.com/docs/ai-gateway)
2. Sign in to Vercel
3. Select the team / project
4. Open AI Gateway settings or usage
5. Create or copy the token / project configuration required by AI Gateway
6. Save the actual SDK variable locally, for example `AI_GATEWAY_API_KEY`
7. Open [Pricing](https://vercel.com/docs/ai-gateway/pricing) and check the Free Tier eligible models list and per-model rate limits; `$5/month` free credits do not cover the full catalog, and purchasing credits moves the team to the paid tier and ends the monthly free credit
8. For CC Switch, first verify whether the current AI Gateway exposes an OpenAI-compatible base URL supported by your installed version; if you need BYOK provider keys, confirm that the account is on a paid plan that supports them

## Human Takeover Points

- Vercel login
- Team / project selection
- Billing or usage-page confirmation

## Final Checklist

- Current team is still under the `$5/month` free-credit rule
- Target model is on the Free Tier eligible models list (being in the full available-model catalog alone does not mean free credits apply)
- Monthly free credit no longer applying after purchased credits is understood
- Actual call path is AI SDK, OpenAI-style gateway, or a project-local proxy
