# Global Maize Trading Frontend — Connected

This version connects the Request a Quote form to the Railway backend.

API:
https://global-maize-trading-backend-production.up.railway.app/api/quotes

The form no longer submits to Formspree. It sends JSON directly to the Railway API.

If the frontend is hosted on a different domain, add that exact frontend origin to the Railway `ALLOWED_ORIGINS` variable.
Do not put any secrets in this frontend.

# Chad — Open Conversational Assistant

Chad now supports natural, open-ended conversation through the secure Railway `/api/chad` endpoint.

- General questions: handled conversationally by the backend AI.
- Company facts: constrained to approved Global Maize Trading information.
- Commercial questions: handled with the real business contact details; Chad does not invent prices, freight, payment terms, availability, discounts, or guarantees.
- Quote requests: continue through the existing `/api/quotes` workflow.
- The OpenAI API key is never stored in this frontend.
