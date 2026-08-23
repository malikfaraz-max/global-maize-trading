# Global Maize Trading Frontend — Connected

This version connects the Request a Quote form to the Railway backend.

API:
https://global-maize-trading-backend-production.up.railway.app/api/quotes

The form no longer submits to Formspree. It sends JSON directly to the Railway API.

If the frontend is hosted on a different domain, add that exact frontend origin to the Railway `ALLOWED_ORIGINS` variable.
Do not put any secrets in this frontend.
