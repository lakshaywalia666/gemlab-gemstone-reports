# GTSC Gemstone Suite

PHP/MySQL report maker and public report lookup prototype. The public demo uses generic GemLab branding, a synthetic schema and fictional reports. Client logos, certification marks and fixed business links have been removed from history.

## Status

Local report lookup and authenticated create/revoke flow are verified. Session authentication, password hashing, CSRF checks and prepared database queries are present. This demonstration does not certify a gemstone or establish accreditation. Review rate limits, audit logging, upload limits and operational security before using real records.

## Run locally

Docker and Compose are required. Set `DEMO_DB_PASSWORD` to a newly generated local value and `DEMO_MAKER_PASSWORD_HASH` to a PHP `password_hash` output for your chosen local maker password. Pass these through your shell; do not commit them.

`docker compose -f compose.demo.yml up --build`

Open http://localhost:8080/ for lookup and `/maker.html` for the editor. The database starts empty with `demo/schema.sql`. No reports, private configuration or production database are included. `PORTFOLIO_DEMO=1` permits cookies over local HTTP; use HTTPS for hosted deployments.

## Verification

PHP syntax checks, missing-configuration behavior, unauthorized write rejection, synthetic report creation, public lookup and revocation were checked locally.

![Fictional report lookup](docs/report-lookup.jpg)

By [Lakshay Walia](https://lakshaywalia.com).
