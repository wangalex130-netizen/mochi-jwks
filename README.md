# mochi-jwks

Public mirror of Google OAuth JWKS (`https://www.googleapis.com/oauth2/v3/certs`) for Mochi's Turf backend.

Why: the production server cannot reach Google directly, so a scheduled GitHub Action syncs the
public signing keys here, and the backend reads them via cdn.jsdelivr.net.

Contents are **public key material only** — no secrets, no user data.
