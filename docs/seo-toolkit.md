# KK SEO toolkit (plugins, skills, MCP servers)

Installed for this workspace on 2026-12-13. Opening this folder in Claude Code and trusting it installs the plugins listed in `.claude/settings.json`.

| Tool | What it adds | Cost | Needs |
|---|---|---|---|
| Claude SEO (`AgriciDaniel/claude-seo`) | `/seo` with 29 sub-skills (audit, technical, schema, local, maps, GEO, content, backlinks, sitemap, Google APIs) and 20 sub-agents | Free (MIT) | Nothing for core skills. Optional extensions need their own API keys. |
| GEO Optimizer (`Auriti-Labs/geo-optimizer-skill`) | GEO audit skill + `geo-optimizer` MCP (score a site 0-100 for AI search, generate llms.txt / schema fixes). CLI: `geo audit --url https://kkcleaningandrestoration.ca/` | Free (MIT) | Python + `uv` |
| OpenSEO (`every-app/open-seo`) | OpenSEO skills (keyword clustering, competitive landscape, SEO audit, link prospecting) + `openseo` MCP at app.openseo.so | Skills free. MCP data needs an OpenSEO account (hosted $10/month) or a DataForSEO key | Sign-in when first used |
| Google Search Console MCP (`AminForou/mcp-search-console`) | Query GSC clicks, impressions, queries, pages, URL inspection, sitemaps from Claude | Free | Google OAuth client secrets JSON; set `GSC_OAUTH_CLIENT_SECRETS_FILE` to its path |

Commands to install by hand (Mac):

```bash
claude plugin marketplace add AgriciDaniel/claude-seo
claude plugin install claude-seo@agricidaniel-claude-seo
claude plugin marketplace add Auriti-Labs/geo-optimizer-skill
claude plugin install geo-optimizer@geoready
claude plugin marketplace add every-app/open-seo
claude plugin install openseo@openseo
pip install geo-optimizer-skill    # geo CLI
```
