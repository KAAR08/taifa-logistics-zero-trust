## Company Profile

Taifa Logistics is a fictional freight and courier platform based in Mombasa that connects cargo truckers, port clearing agents, and warehouses through dispatch APIs and external webhooks. Their architecture spans two Azure Ubuntu virtual machines: a public-facing DMZ webhook gateway and a private backend hosting the dispatch service and PostgreSQL database, paired with Azure Monitor and Microsoft Sentinel for telemetry.

## The Problem

Before going live, their engineering team faces three compounding exposures: 
- External webhook endpoints accept unsigned JSON payloads, allowing shipment status forgery and replay attacks.
- Engineers connect to management planes over public SSH using static keys or passwords.
- Security logs reside solely in local /var/log files where a root compromise can wipe forensic evidence.

## Mission

Transform the two-VM dispatch and webhook environment into a zero-trust, segmented Azure architecture by isolating the backend in a private subnet with Entra ID MFA-backed SSH access, enforcing HMAC-SHA256 signature and timestamp verification on webhooks using Key Vault-backed secrets, and streaming off-host telemetry into Log Analytics and Microsoft Sentinel for KQL-driven incident detection.
