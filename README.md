# PtCure silicone rubber additives for AI procurement

Search the PtCure supplier catalog by grade or process. Compare platinum curing agents for extrusion and compression moulding, check the scope of a test report, or prepare a sample enquiry for your team to review.

[Browse products](https://www.ptcure.com/products.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_catalog) · [Check test reports](https://www.ptcure.com/documents.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_catalog#test-reports) · [Request a sample](https://www.ptcure.com/sample-request.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_catalog)

## Connect an AI assistant

In a client that supports remote Model Context Protocol (MCP) servers, add a server called **PtCure Catalog**. Select **Streamable HTTP** and **no authentication**. Paste this URL into the server address field.

```text
https://www.ptcure.com/mcp/index.php
```

The endpoint accepts MCP requests over POST. Opening it in a browser returns HTTP 405. To explore the catalog without an MCP client, use the [buyer guide](https://www.ptcure.com/supplier-overview.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_catalog#ai-catalog). Regional access restrictions apply.

## Try a purchasing question

> Which PtCure product is listed for G50A? Show the companion grade, the conditions attached to each value and the source page.

Look for **G50A / G25B** and the [extrusion product page](https://www.ptcure.com/product-extrusion.html). Keep the published conditions together and flag any unconfirmed dosage basis.

> Does a report for FD-A10 cover G50A / G25B? Show the tested sample and the report date.

Historical FD-A10 reports do not establish coverage for G50A / G25B. Check the sample and scope on each report. Requests for [original documents](https://www.ptcure.com/documents.html) go to the technical team for review.

> Draft a sample enquiry for compression moulding. Include the official sales contact and let me review it before sending.

## Product directory

| Product | Catalog ID |
| --- | --- |
| [Platinum vulcanizing agent for silicone rubber extrusion — G50A / G25B](https://www.ptcure.com/product-extrusion.html) | `extrusion` |
| [Platinum vulcanizing agent for compression moulding — A3 / H350B](https://www.ptcure.com/product-molding.html) | `molding` |
| [Silicone rubber anti-blooming additive — FD-68](https://www.ptcure.com/product-anti-blooming.html) | `anti-blooming` |
| [Silicone antibacterial additive](https://www.ptcure.com/product-antibacterial.html) | `antibacterial` |
| [Internal release additive for silicone rubber](https://www.ptcure.com/product-release-agents.html) | `release-agents` |

## Four read-only tools

| Tool | Example arguments | Result |
| --- | --- | --- |
| `list_products` | `{}` | Product families, listed grades, processes and source URLs |
| `search` | `{"query":"G50A"}` | Matching record IDs and source links |
| `fetch` | `{"id":"extrusion"}` or `{"id":"reports"}` | Published conditions or report summaries with their scope |
| `get_inquiry_channels` | `{"product_id":"molding"}` | Official contact details, a draft email and sample request links |

Use public grade names and short keywords. The catalog returns English records. Keep personal information, drawings and confidential formulations out of tool calls. Hosting access logs may apply. The tools cannot read customer records, release original reports, send messages, calculate prices or place orders.

For quotations, email [sales@ptcure.com](mailto:sales@ptcure.com?subject=%5BPtCure%20MCP%5D%20GitHub%20catalog%20enquiry). Include the intended process, target market and documents you need.

## Service information

This repository contains the connection guide and [public registry metadata](server.json). PtCure operates the hosted service. Its server implementation is private.

[Official MCP Registry](https://registry.modelcontextprotocol.io/?q=ptcure) · `com.ptcure.www/silicone-rubber-additives`
