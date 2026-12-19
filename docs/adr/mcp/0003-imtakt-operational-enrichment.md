> Quelle: [`mcp/docs/decisions/0003-imtakt-operational-enrichment.md`](https://github.com/sphr2k/mcp/blob/b829fcedce6ef4b6753157c1761e23819a281ed8/docs/decisions/0003-imtakt-operational-enrichment.md). Status und Inhalt beziehen sich auf diese Revision.

# 0003: Automatically enrich the ImTakt MCP boundary

Status: accepted for implementation (issue #14).

## Decision

Use a managed Streamable HTTP MCP proxy in front of the existing ImTakt endpoint, retaining the existing tool discovery. It runs as its own Portal server `imtakt-plus`: Cloudflare cannot change an existing server's hostname or auth type in place, and a separate server keeps the external `imtakt` server as the rollback target. Keep the public Netnou API as the supplementary operational-data source; do not import a second routing graph or require agents to orchestrate an additional MCP tool.

The original ImTakt routing and statistics are authoritative for the generated options and predictions, but an explicitly matched, fresh cancellation or skipped boarding/alighting stop is authoritative negative operational evidence. Unknown evidence is distinct from confirmed service. Preserve provenance and mark unusable journeys without silently recomputing the original routing or risk model. Require a trip-level identity in addition to the station mapping; ambiguous or unavailable evidence fails closed.

## Consequences

The proxy adds upstream I/O and depends on a non-SLA community API for supplementary evidence. Bound the work per request, cache the immutable station index, and retain the original upstream output when supplementary data is unavailable. The integration does not guarantee realtime coverage or reroute around cancelled services. This avoids changing the gateway controller, adding persistent infrastructure or relying on per-agent routing skills. Private infrastructure owns the eventual upstream switch and rollback.
