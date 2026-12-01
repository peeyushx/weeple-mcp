# Security policy

The Weeple Logistics Tools MCP server is a hosted, read-only service at `https://www.weeple.in/mcp`. It needs no authentication, stores no personal data and performs no writes.

## Reporting a vulnerability

Please email **growth@weeple.in** with the subject "MCP security". Include what you found, how to reproduce it and any request or response samples. Please do not open a public issue for security reports.

We aim to acknowledge reports within 3 working days.

## Scope

- The MCP endpoints `https://www.weeple.in/mcp` and `https://www.weeple.in/mcp/full`
- The configuration files in this repository

Please do not run load tests or automated scans that exceed the published rate limit (about 120 requests a minute per client).
