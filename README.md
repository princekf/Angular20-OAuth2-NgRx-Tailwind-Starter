## Angular20‑OAuth2‑NgRx‑Tailwind‑Starter

A modern starter kit for building secure, scalable Angular 20 apps with OAuth2/OIDC (Auth Code + PKCE), NgRx (signals), and Tailwind CSS. Batteries included for DX: typed environments, ESLint + Prettier, route guards, API layer, feature‑first architecture, and optional API mocking.

### Features

* Angular 20 (standalone, signals, zoneless‑ready)
* OAuth2/OIDC auth (Authorization Code + PKCE) with refresh handling & auto‑login
* NgRx (Signals) for state management
* createSignalActionGroup, typed feature stores, selectors, and effects
* Tailwind CSS with a clean, utility‑first design system
* Router Guards: auth, role/scope, and lazy‑loaded protected routes
* API Layer: typed HttpClient + interceptors (Auth, Error, Retry)
* Env Config: build‑time typed environments + runtime configuration hook
* Testing: Jest + Testing Library for components, services, and effects
* Tooling: ESLint, Prettier, Husky (pre‑commit), Commitlint, GitHub Actions (sample)
* Mocking (optional): MSW for browser tests/dev & Prism (OpenAPI) mock server

### Tech Stack

* Framework: Angular 20
* Auth: OAuth2/OIDC (provider‑agnostic: ORY, Keycloak, Auth0, Azure AD, etc.)
* State: NgRx Signals (actions/effects) + signal selectors
* Styles: Tailwind CSS
* Build: Angular CLI + Vite‑powered dev server
* Tests: Jest, @testing-library/angular
* Package Manager: yarn

## Icon list
* https://icons.getbootstrap.com/