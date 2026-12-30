# JobsDirect-MCP

**English** | [Türkçe](README.tr.md)

JobsDirect-MCP is an open-source [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for local job discovery, deterministic ATS fit scoring, truthful resume tailoring, and hiring-contact verification. It runs on your own machine without paid career SaaS subscriptions or external resume uploads.

It connects MCP-compatible clients (Antigravity, Claude Desktop, Cursor, [ALP Terminal](https://github.com/netizen4-bit2/alpai), or local Ollama agents) directly to public job portals and company ATS boards—Greenhouse, Lever, Ashby, Workable, SmartRecruiters, LinkedIn, Himalayas, Kariyer.net, Remote.co, CareerHound, and HiredChina—and organizes all generated resumes, cover letters, reports, and trackers locally under `Desktop/Job_Search_Results/`.

---

## Features

- **Direct-ATS and multi-portal search:** Queries company ATS boards and public job portals with automatic closed/expired listing detection in English and Turkish.
- **Deterministic 4-tier ATS fit gate:** Scores candidate-to-job compatibility across Domain Affinity (40%), Qualifications and Experience (20%), Functional Core Skills (30%), and Logistics and Language (10%) before generating documents.
- **Truthful resume and cover letter tailoring:** Mirrors required job-description keywords using only verified achievements from the candidate's source CV—no invented metrics or credentials—and flags real skill gaps transparently.
- **Word (`.docx`) and HTML CV export:** Generates clean executive `.docx` resumes, Canva-style `.docx`/`.html` templates, 250-word cover letters, and styled Excel/CSV match reports inside `Desktop/Job_Search_Results/`.
- **LinkedIn Boolean alignment and interview prep:** Produces recruiter-oriented Boolean search strings, profile copy, and role-specific STAR interview questions.
- **Local employer OSINT and SMTP verification:** Enumerates career subdomains via Certificate Transparency logs (`crt.sh`), inspects DNS MX records, decodes Cloudflare-obfuscated emails, and runs local port-25 SMTP checks with catch-all detection.
- **Bundled Agent Skills and Antigravity plugin manifest:** Includes `skills/hybrid-ats-positioning/SKILL.md`, `skills/osint-hiring-bypass/SKILL.md`, `.antigravity-plugin/plugin.json`, and `mcp_config.json`.

---

## Tools

| Tool | Purpose |
| :--- | :--- |
| `find_jobs_from_profile` | End-to-end pipeline: reads a profile URL or CV, searches matching roles, scores fit, and exports ranked reports and tailored CVs. |
| `search_jobs` | Searches direct ATS boards and public job portals with active/expired filtering. |
| `get_job_details` | Fetches full job requirements, expiration status, and recruiter emails from a posting URL. |
| `evaluate_job_fit` | Runs the deterministic 4-tier ATS fit engine and returns a structured score and verdict. |
| `tailor_resume` | Builds a JD keyword mirroring matrix, STAR bullets from verified CV lines, and gap-bridging notes. |
| `generate_cover_letter` | Drafts a concise cover letter (under 250 words) anchored to a verified achievement. |
| `optimize_linkedin_profile` | Generates headlines, a recruiter Boolean search bank, and About copy aligned to a target role. |
| `generate_interview_prep` | Produces 10 role-specific STAR interview questions covering domain, skills, gaps, and leadership. |
| `prepare_job_application` | Runs job fetch, fit scoring, resume tailoring, cover letter, interview prep, and optional contact lookup in one call. |
| `export_to_docx` | Exports resumes, cover letters, or reports as formatted Word (`.docx`) files inside `Desktop/Job_Search_Results/`. |
| `export_canva_template_cv` | Exports minimalist two-column `.docx` and print-ready `.html` CVs. |
| `save_search_results_folder` | Archives ranked matches into `job_matches.xlsx`, `job_matches.csv`, `.docx`, Markdown, and JSON. |
| `scrape_profile_or_page` | Cookieless scraper for public profiles, portfolios, and company pages. |
| `osint_employer_recon` | Passive domain recon via `crt.sh` subdomains, DNS MX lookup, and Schema.org extraction. |
| `enrich_hiring_contacts` | Discovers and verifies hiring-team emails using local port-25 SMTP checks with catch-all defense. |
| `track_application` | Logs and updates applications in `Desktop/Job_Search_Results/job_applications_tracker.csv`. |
| `lookup_salary_benchmark` | Returns reference salary ranges by role and location. |

---

## Quick start

JobsDirect-MCP requires Python 3.10+ and Git.

```bash
git clone https://github.com/netizen4-bit2/jobsdirect-mcp.git
cd jobsdirect-mcp
pip install -r requirements.txt
playwright install chromium
```

### Install as an Antigravity plugin

```bash
agy plugin install https://github.com/netizen4-bit2/jobsdirect-mcp
```

### Configure in an MCP client

Add the server to your MCP client configuration (`mcp_config.json`, `claude_desktop_config.json`, or Cursor MCP settings):

```json
{
  "mcpServers": {
    "jobsdirect": {
      "command": "python",
      "args": [
        "/path/to/jobsdirect-mcp/jobs_direct.py"
      ]
    }
  }
}
```

On Windows, use forward slashes (`C:/path/to/jobsdirect-mcp/jobs_direct.py`) or escaped backslashes (`\\`).

### Use with ALP Terminal

If you use [ALP Terminal](https://github.com/netizen4-bit2/alpai), paste `https://github.com/netizen4-bit2/jobsdirect-mcp` into **Settings > Active MCP Servers** to install and register all 17 tools automatically.

### Standalone CLI

To run with a local Ollama model without an external MCP client:

```bash
python agent.py
```

---

## Project structure

```text
jobsdirect-mcp/
├── jobs_direct.py               # FastMCP server exposing all 17 career tools
├── agent.py                     # Local Ollama CLI runner
├── .antigravity-plugin/
│   └── plugin.json              # Antigravity plugin manifest
├── mcp_config.json              # Portable MCP server config
├── assets/logo.svg              # Plugin icon
├── skills/
│   ├── hybrid-ats-positioning/SKILL.md
│   └── osint-hiring-bypass/SKILL.md
├── output/                      # Local archive directory
└── requirements.txt
```

---

## Privacy and responsible use

All resume parsing, fit scoring, and document generation run locally on your machine—candidate files are not uploaded to third-party resume platforms. When using the OSINT contact tools, query only publicly available corporate information and comply with applicable data-protection and outreach laws.

---

## License and support

Licensed under the [MIT License](LICENSE).

- Source: [github.com/netizen4-bit2/jobsdirect-mcp](https://github.com/netizen4-bit2/jobsdirect-mcp)
- Companion desktop client: [ALP Terminal](https://netizen4-bit2.github.io/alpai/)
- Support open development: [Patreon](https://www.patreon.com/netizen4_bit) · [Open Collective](https://opencollective.com/alpai)
- Custom integrations: [LinkedIn](https://www.linkedin.com/in/nihatkasim)
