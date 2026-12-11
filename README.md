# TimoScout: AI job search for your AI assistant

TimoScout lets Claude, ChatGPT, and other AI assistants search current AI jobs across 67 countries. Ask in plain language to find open roles with the employer, location, work arrangement, employer-disclosed salary range, and a link to each job page.

Server address: `https://mcp.timoscout.com/mcp`

It uses the Model Context Protocol (MCP) over Streamable HTTP. Searching needs no account and no API key. TimoScout does not charge candidates or employers; your AI assistant's own plan still applies.

## What it covers

- Career-site AI roles at mid-level and above (2+ years experience), posted in the last 30 days and checked daily
- Employer jobs published through a connected assistant to accept TimoScout applications, at any seniority level including entry-level, open until closed or their closing date
- Employer job links added on the website, listed for 30 days
- 67 countries worldwide, across North America, Europe, the Middle East, Asia-Pacific, Latin America and Africa
- Taken from more than 9,000 tracked employer career sites and rebuilt every day

Ask your assistant for the catalogue status to see today's job and employer counts.

## Example prompts

- Find remote senior AI engineer jobs in the US with a salary over $200k.
- AI product manager jobs in London with a salary range.
- Which AI jobs ask for Claude Code experience? Compare the skills and requirements of the first 5 matching roles.
- Forward deployed engineer jobs in Texas that disclose a salary.
- Is Anthropic hiring? Show their open AI roles.
- How many current AI jobs does TimoScout list by role and by country, and how many disclose a salary range?

## Connect it

### Claude (web and desktop apps)

1. Go to **Customize > Connectors**, select **Add**, then **Add custom connector**.
2. Enter the server address above, and a name if the dialog asks for one, then click **Continue**.
3. Check the name and the sign-in setting Claude detected, then click **Add**.
4. If the connector shows **Connect**, click it and sign in if TimoScout asks you to. Search works without signing in.
5. In a chat, click **+**, select **Connectors** and turn TimoScout on.

On Team and Enterprise plans an Owner adds the connector under **Organization settings > Connectors**, and members then connect it. Source: [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted).

### ChatGPT

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins), click the plus button and choose **Add custom MCP server**.
2. Enter a name and description, for example TimoScout and "Find AI jobs".
3. Under **Connection**, choose the public endpoint and enter the server address above, including `/mcp`.
4. Choose **No authentication** for search only, or **OAuth** to use your Timo candidate account or your employer account.
5. Review the notice, confirm and click **Create as a plugin**.
6. Install the plugin and start a new conversation. Choose **Work** as the chat type, because Work chats can use your connected plugins, then type `@` and select TimoScout.

If Work is not available in your interface, use [OpenAI's connection guide](https://developers.openai.com/plugins/quickstart) to check access for your account. Your account or workspace settings decide whether you can add a custom MCP server. Source: [Connect to ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Claude Code

```bash
claude mcp add --transport http timoscout https://mcp.timoscout.com/mcp
claude mcp list
```

Add `--scope user` to use it in every project, or `--scope project` to share it through `.mcp.json`:

```json
{
  "mcpServers": {
    "timoscout": {
      "type": "http",
      "url": "https://mcp.timoscout.com/mcp"
    }
  }
}
```

To use account tools, run `/mcp` inside Claude Code and sign in. Source: [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp).

### Cursor

Add this to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "timoscout": {
      "url": "https://mcp.timoscout.com/mcp"
    }
  }
}
```

Then open **Customize** in the sidebar and check that the server is on. Source: [Cursor MCP documentation](https://cursor.com/docs/mcp).

### VS Code

Run **MCP: Add Server** from the Command Palette, choose **HTTP (HTTP or Server-Sent Events)**, enter the server address and give it the ID `timoscout`. Or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "timoscout": {
      "type": "http",
      "url": "https://mcp.timoscout.com/mcp"
    }
  }
}
```

Sources: [Add and manage MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) and the [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

### Any other MCP client

Use the server address with the Streamable HTTP transport. No headers are needed for search. For account tools, the client registers itself on `www.timoscout.com` with OAuth 2.0 dynamic client registration and signs in with PKCE. Client ID metadata documents are not supported. An app on your own device finishes sign-in on a local address (`http://localhost` or `http://127.0.0.1`, on any port).

## Tools

These six tools need no account.

| Tool | What it does |
| --- | --- |
| `search_jobs` | Search with keywords or a plain sentence, plus filters. Returns up to 25 jobs per call with title, employer, location, work arrangement, employer-disclosed salary range, posting date, a short summary, skills, and the job page link. |
| `get_job` | Read one job in full. Accepts the job ID, the TimoScout job page URL or the last part of that URL. |
| `get_catalogue_status` | The date of the list, how many jobs and employers it holds, and the values each filter accepts. |
| `get_market_stats` | Dated counts for citing: jobs and employers, new jobs in the last 7 days, jobs by role, country, and work arrangement, the most requested skills, and how many jobs include a salary range. Each number comes with its counting rule. |
| `search` | Research-style search. Returns `results` with `id`, `title`, `url` and a short text. |
| `fetch` | Research-style fetch. Returns the `id`, `title`, `text`, `url` and `metadata` of one job. |

`search_jobs` filters:

| Filter | Accepts |
| --- | --- |
| `query` | Keywords or a sentence, for example: remote senior AI engineer jobs paying over $200k |
| `country` | Any of 67 countries as a two-letter code or a country name, for example US, UK, CA, DE, FR, IN, SG, JP, AU or BR. GB is accepted for UK. Regions such as Europe or Middle East also work in a sentence. |
| `location` | A city, state, province or region, for example London, Texas or Bay Area |
| `workplace` | remote, hybrid or onsite |
| `role`, `skill`, `seniority` | The ID or the label shown by `get_catalogue_status`. Common names such as "research scientist" also work. |
| `employer` | An employer name. Small differences in spelling are tolerated. |
| `postedAfter` | A date, YYYY-MM-DD |
| `hasSalary`, `minSalary`, `currency` | Only roles with a disclosed salary, a minimum salary, and its currency (USD, GBP, CAD, or EUR) |
| `sort` | relevance, newest, or pay (sorts by disclosed salary) |
| `limit`, `offset` | Page size up to 25 and the starting position |

## Accounts

Nine more tools need an account. Your assistant signs you in with OAuth 2.0 on `www.timoscout.com` (dynamic client registration with PKCE) when it first needs one of them.

- **Candidates** use a Timo candidate account, created at the [Timo Jobs signup page](https://portal.timolabs.dev/join/jobs). A candidate can get an employer's application link, apply to jobs that accept applications through TimoScout, list applications and withdraw one.
- **Employers** use an approved employer account, registered at [TimoScout for employers](https://www.timoscout.com/employers/register). An employer can post a job located in the United States, United Kingdom, Canada, UAE or Saudi Arabia, list their jobs and close a vacancy. Submitted applications are reviewed on the TimoScout website.
- `get_account_context` is used by both candidate and employer connections. It shows which account is connected and what it can do.

Publishing or closing a job, submitting an application, and withdrawing an application each show a preview and wait for your confirmation.

Applications are deleted 90 days after the job closes or expires, and withdrawing an application deletes the resume, cover note and answers stored on TimoScout; it cannot recall copies the employer has already received.

## How search works

- Words match whole words only. "intern" does not match "internal".
- Words that employers write together, such as "prompt engineering" or "Claude Code", are matched as a phrase.
- Results are ordered by where the words were found: title, then employer, skills and location, and last the jobs that only mention the words in the description. Each job says where it matched.
- Locations, remote or hybrid preferences, seniority levels, and minimum salary figures in your sentence are applied automatically as filters and reported back.
- An empty result explains what the catalogue covers and suggests a nearby search that returns open roles.

## What to keep in mind

- Salary ranges appear only when the employer discloses them in the job posting. TimoScout does not estimate salaries or convert between currencies, and most career-site postings do not state the salary period.
- A posted job can state its salary range in USD, GBP, CAD, EUR, AED or SAR. A minimum-salary search compares ranges in USD, GBP, CAD or EUR only, so a salary stated in AED or SAR shows on the job but is not matched by that filter.
- Work arrangement (remote, hybrid, or on-site) reflects what the employer states in the posting. Many postings omit this field, and a remote label does not guarantee worldwide hiring eligibility.
- Seniority and role reflect TimoScout's classification of the job title and do not represent a verified employer requirement.
- Career-site postings stay listed for up to 30 days after the employer posted them and are checked daily; a job can still close between daily checks, so open the job page to confirm before applying. Job links employers add on the website stay listed for 30 days, and jobs accepting TimoScout applications stay open until closed or their closing date.
- Job descriptions are the employers' own text.

## Privacy, terms and support

- [Privacy policy](https://mcp.timoscout.com/privacy)
- [Terms](https://mcp.timoscout.com/terms)
- [Setup guide](https://mcp.timoscout.com/docs)
- [Contact and support](https://www.timoscout.com/contact)
- [TimoScout website](https://www.timoscout.com)

Published by TimoLabs, a brand of Amotion Artificial Intelligence Developing LLC (Dubai, UAE).

## For directories and registries

`server.json` in this repository describes the server for the official MCP Registry. Its name is `com.timoscout/ai-jobs`.
