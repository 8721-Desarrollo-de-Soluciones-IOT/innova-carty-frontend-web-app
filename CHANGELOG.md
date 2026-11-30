# Changelog

## [0.3.0] - Sprint 2

### Added
- Connection to the Spring Boot backend on Render (`apiBaseUrl`), with the JWT sent in every request.
- Spanish and English with a language switch, and a badge for the physical prototype `CART-0427`.

### Changed
- Only staff accounts (`ADMIN`) can sign in; shopper accounts use the mobile app.
- The json-server fake API is kept only for local development (`npm run start:fake`).

### Removed
- The fake API function deployed on Vercel.

## [0.2.0] - Sprint 1

### Added
- Staff sign-in, dashboard, cart list and detail with weight discrepancy and PIN unlock, alerts and catalog with tolerances (US11, US13).
- json-server fake API under `/api/v1` and deployment on Vercel.
