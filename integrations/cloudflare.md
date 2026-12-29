# Cloudflare

Connect a **Cloudflare API token** to an agent so JoAi can read zone analytics (site metrics / monthly reports) and run [Cloudflare warps](https://docs.joai.ai/warps/general) (`@cloudflare/*`).

## Requirements

- An active JoAi agent
- A Cloudflare API token with the scopes for the work you need:
  - **Zone → Analytics → Read** for site metrics / monthly reports
  - **Zone → Read** to list zones
  - **Zone → DNS → Read** to list DNS records
  - **Zone → DNS → Edit** to create, update or delete DNS records (including domain cutovers)
  - **Zone → Cache Purge** to purge cached content
- Optional: Cloudflare **Account ID** for account-level warps (Workers, KV). Account API tokens (`cfat_…`) always require it

## Setup

1. Open **Agent settings → Integrations** → **Cloudflare**
2. Paste your API token (required on first connect)
3. Optionally add an Account ID
4. Click **Connect Cloudflare** (or **Update** to replace the token / set account ID)

The token is stored encrypted as an agent secret (`CLOUDFLARE_API_TOKEN`). Monthly site reports pick any team agent that has this secret.

From **Sites**, turning on **monthly report** with source `cloudflare` opens the shared Cloudflare setup dialog if no agent on the team has a token yet — connect there, then the report turns on.

## How it works

- **Site metrics / monthly reports** — `metrics-query` and the monthly report job use the token on an agent that has Cloudflare connected
- **Warps** — `@cloudflare/*` actions resolve `CLOUDFLARE_API_TOKEN` (and optionally `CLOUDFLARE_ACCOUNT_ID`) from the executing agent
  - DNS: `@cloudflare/list-zones`, `@cloudflare/list-dns-records`, `@cloudflare/create-dns-record`, `@cloudflare/update-dns-record`, `@cloudflare/delete-dns-record`
  - Cache: `@cloudflare/purge-cache`
  - Account: `@cloudflare/list-workers`, `@cloudflare/list-kv-namespaces`, `@cloudflare/kv-read`, `@cloudflare/kv-write`

## Custom domains and DNS

Use the JoAi site warps with Cloudflare DNS warps for a domain cutover:

1. Save the custom domain with `joai/site-update`; the response includes `customDomainVerificationRecordName/Value`.
2. Verify ownership with `joai/site-custom-domain-verify` after adding the DNS TXT record (`_joai-verify.<domain>`) or serving the token at `https://<domain>/.well-known/joai-site-verification/<token>`.
3. Point the domain's DNS record at the site host with `@cloudflare/create-dns-record`, or change it in place with `@cloudflare/update-dns-record` (preferred during cutovers so you don't delete and recreate a live record).
4. Call `@cloudflare/purge-cache` when old HTML or redirects are still cached.

## Limits

- Per-agent credential — connect Cloudflare on the agent that should run metrics or warps
- Zone analytics needs the zone tag as the site’s **metrics resource**
- Token scope must allow the Cloudflare APIs you call — a token limited to analytics cannot change DNS records

## Related

- [Sites](/sites) — brandless sites, metrics, monthly reports
- [Integrations overview](/integrations/)
- [Agents](/agents)
