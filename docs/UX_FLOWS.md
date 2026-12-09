# UX journeys and interaction design

R: navigation: Overview, Facts, Documents, Conflicts, Activity, Connected apps, Privacy & AI, Data controls. Overview presents next action and unresolved conflicts; no vanity metrics. Each surface has keyboard, narrow-screen, loading, empty, denied, offline, success and error states.

1. **Onboarding:** explain hosted vault vs on-device processing vs optional cloud AI vs connected assistants. Sign in; add a fact; ask user to verify, show manual source and visibility.
2. **Document:** select file; explain limits and upload to hosted vault; processing → candidates with page/section and bounded evidence → verify/edit/reject. If local companion offline, offer manual entry; no silent upload to cloud AI.
3. **Conflicts:** compare values, provenance and validity; ask user to select/edit or defer; block use until explicit resolution.
4. **Browser:** action opens panel → connection/status → explicit Inspect (invocation must already grant activeTab) → inspecting/no supported fields/denied → proposal/manual/conflict/no evidence → source and current origin shown → approve one → stale/fill failed/fill success. Switching tab, navigation, DOM changes, frame changes or expired session invalidate prior approval. Site can read any value after fill: display origin and phishing warning; do not imply the extension can control recipient use. Never submit.
5. **Settings:** per-provider toggles default off, purpose/data categories/retention/location disclosures and revocation; distinguish assistant client's own retention. Export is a user-initiated downloadable manifest; deletion requests show progress, partial failures and backup delay.
6. **Connect:** identify client and requested scopes; grant/deny; per-client last used and revoke. `evidence:search` separate; no capability creep.

R: target WCAG 2.2 AA, programmatic labels and status announcements, visible focus, keyboard-only navigation, non-color-only state, 4.5:1 text contrast, reduced motion, 200% zoom, 320 CSS px width; test actual panel dimensions and screen-reader announcements. Reference [WCAG 2.2](https://www.w3.org/TR/WCAG22/). Do not assume a panel button itself creates activeTab; user must invoke extension and tested tab permission must remain live.
