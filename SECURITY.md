# Security policy

growthOS is a single-user app that runs on your own machine. The API binds to
`127.0.0.1`, pins the Host header and checks Origin; OAuth uses state with
constant-time comparison plus PKCE; tokens are stored with Windows DPAPI and
never in plaintext; YAML is parsed with `safe_load` only; uploads are capped in
size, pages and zip expansion. It reads untrusted content (competition feeds,
email, uploaded CVs, LLM output), so anything that turns that content into code
execution, script in the UI or a leaked token counts as a vulnerability.

## Reporting a vulnerability

Please report privately through this repository's **Security → Report a
vulnerability** tab (GitHub private vulnerability reporting), not a public issue.
I aim to acknowledge within a few days and to fix or explain within 90 days.
