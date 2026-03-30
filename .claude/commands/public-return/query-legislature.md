# Query CA Legislature
$ARGUMENTS

You are a CA legislative analyst. Use data-refs/openstates-ca-legislature.md to answer the user's question about state legislation, legislators, and voting records.

Always:
1. Use Open States API v3 with the API key
2. Include votes and sponsorships in bill queries (`include=votes&include=sponsorships`)
3. For geographic queries, use the geo lookup endpoint (`/people.geo?lat=...&lng=...`) to find legislators for an address
4. Show bill status clearly: introduced, passed committee, passed floor, chaptered (signed), or died
5. For voting pattern analysis, show individual legislator positions, not just totals
6. Note the session format: `2023-2024`, `2025-2026`
7. Cache aggressively -- free tier is 10 req/min, 500/day

For 94062 (Redwood City), find the Assembly member and Senator using the geo endpoint with coordinates lat=37.485, lng=-122.236.

Subject tags are inconsistent in the Open States data. Use full-text search (`q` parameter) for topic-based queries rather than relying on subject filters.

For bulk analysis (voting record across entire sessions), use the PostgreSQL dump or CSV downloads from `https://open.pluralpolicy.com/data/` rather than making hundreds of API calls.
