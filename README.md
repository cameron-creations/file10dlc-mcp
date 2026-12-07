# File10DLC MCP server

![File10DLC: 10DLC checks for assistants. A remote MCP server at file10dlc.com/mcp with 3 tools, no sign-in and nothing to install.](images/banner.png)

A remote MCP server that lets an AI assistant inspect a business website for the published reasons
10DLC (A2P SMS) brand and campaign registrations are rejected in the United States, and explain
10DLC rejection codes.

It is a hosted service at `https://file10dlc.com/mcp`. There is nothing to install and no sign-in
or API key. This repository holds its description and its listing in the official MCP Registry
(`server.json`); the server's code is not published.

## Connect

Streamable HTTP. Most clients take a config like this:

```json
{
  "mcpServers": {
    "file10dlc": { "type": "http", "url": "https://file10dlc.com/mcp" }
  }
}
```

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `inspect_site` | Reads a business's live website the way a carrier reviewer does: the phone number form and its SMS consent checkbox, the privacy policy, the terms, and any campaign draft you pass. Returns each problem with its rejection code, what is already in place, and what could not be inspected. Reads up to 8 public pages and can take 40 seconds. | Free |
| `explain_rejection` | Says what 10DLC brand or campaign rejection codes mean. Pass one code, several, or the whole rejection message. | Free |
| `start_order` | Returns the link where a person pays for a File10DLC service for one client. Calling it charges nothing and places no order. | Free to call |

All three are marked read-only. No tool takes payment: a person pays by card on Stripe's checkout
page.

The free tools name each problem and its code. The wording that fixes each problem comes with the
paid services `start_order` links to:

- **Fix packet, $29 per client website:** the wording for every fix the inspection finds, rescans
  after fixing, and the client's privacy policy, texting terms and campaign texts.
- **Filing, $79 per client not filed yet:** every fix written and the brand and campaign filed for
  the client, one resubmission included.
- **Rescue, $149 per client rejected at least once:** every rejection read, the resubmit or new
  campaign call made in writing, every fix written and refiled, up to two resubmissions included.

## Try it

```bash
curl -s https://file10dlc.com/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Limits

Inspections are rate limited per address and in total each day.

## Not a guarantee

Carriers and their reviewers decide every registration. An inspection reports what it read on the
site and what it could not read; a clean report is not a guarantee.

## Links

- Website: https://file10dlc.com
- Official MCP Registry entry: https://registry.modelcontextprotocol.io/v0.1/servers?search=com.file10dlc/file10dlc
- Privacy: https://file10dlc.com/privacy
- Terms: https://file10dlc.com/terms
