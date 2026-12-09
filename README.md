# Open B2B MCP & n8n Data Automation Suite (Powered by Apify)

A curated collection of **MCP-ready B2B web auditors, compliance monitors, and structured scrapers** for Claude Desktop, Cursor, Windsurf, and **n8n / Make** workflows. No login walls, typed JSON schemas, and predictable Pay-Per-Event billing.

## 1-Click Claude Desktop / Cursor MCP Setup
Copy `claude_desktop_config.json` into your MCP client configuration and set your free `APIFY_TOKEN`:
```json
{
  "mcpServers": {
    "apify-b2b-tools": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "risimwell/uspto-patent-assignment-history-scraper,risimwell/sec-form-13f-institutional-holdings-scraper,risimwell/uspto-patent-assignment-scraper,risimwell/sec-form-sd-conflict-minerals-checker,risimwell/epa-water-system-facility-scraper,risimwell/energy-star-certified-products-scraper,risimwell/uspto-trademark-status-checker,risimwell/clinicaltrials-gov-study-results-scraper,risimwell/gleif-lei-company-checker,risimwell/federal-register-compliance-monitor,risimwell/bulk-crossref-doi-citation-enricher,risimwell/bulk-rendered-dynamic-pricing-meta-extractor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Live B2B Tools Directory
| Tool | Use Case | Price / 1,000 | Apify Store |
| :--- | :--- | :---: | :--- |
| **USPTO Patent Assignment History Scraper** | Extract complete USPTO patent assignment records, ownership transfers, assignors, assignees, and conveyance lo | `$4` | [Open Tool](https://apify.com/risimwell/uspto-patent-assignment-history-scraper) |
| **SEC Form 13F Institutional Holdings Scraper** | Extract quarterly SEC Form 13F filings from hedge funds and institutional investment managers. Track equity ho | `$3` | [Open Tool](https://apify.com/risimwell/sec-form-13f-institutional-holdings-scraper) |
| **USPTO Patent Assignment Scraper - IP Transfer** | Extract real-time USPTO patent ownership assignments, corporate reassignments, mergers, and collateral records | `$4.5` | [Open Tool](https://apify.com/risimwell/uspto-patent-assignment-scraper) |
| **SEC Form SD Conflict Minerals Checker** | Monitors and extracts SEC Form SD disclosures on conflict minerals and supply chain compliance (Dodd-Frank Sec | `$4.5` | [Open Tool](https://apify.com/risimwell/sec-form-sd-conflict-minerals-checker) |
| **EPA Water System Facility Scraper — SDWIS Data Lookup** | Extract public water system facility data, compliance metadata, population served, and water source classifica | `$2` | [Open Tool](https://apify.com/risimwell/epa-water-system-facility-scraper) |
| **ENERGY STAR Certified Products Scraper** | Extract certified energy-efficient products, technical specifications, brand info, and compliance data from th | `$1.5` | [Open Tool](https://apify.com/risimwell/energy-star-certified-products-scraper) |
| **USPTO Trademark Status Checker — Official Registry Lookup** | Track trademark application progress, serial numbers, attorney of record, and opposition filings directly from | `$2` | [Open Tool](https://apify.com/risimwell/uspto-trademark-status-checker) |
| **ClinicalTrials.gov Study Results Scraper — NIH API Data** | Extract clinical trial metadata, recruitment status, sponsor details, and intervention types from the official | `$2.5` | [Open Tool](https://apify.com/risimwell/clinicaltrials-gov-study-results-scraper) |
| **GLEIF LEI Company Checker & Legal Entity Identifier Lookup** | Verify global entity ownership, LEI codes, and registration status against the official GLEIF golden source da | `$2.5` | [Open Tool](https://apify.com/risimwell/gleif-lei-company-checker) |
| **US Federal Register Regulations Scraper — Gov API** | Monitor and filter daily US Federal Register documents, proposed rules, and executive orders by agencies, keyw | `$15` | [Open Tool](https://apify.com/risimwell/federal-register-compliance-monitor) |
| **Crossref DOI Citation & Academic Metadata Scraper** | Batch extract metadata, citation counts, reference lists, funder IDs, and licensing terms from Crossref API us | `$3.5` | [Open Tool](https://apify.com/risimwell/bulk-crossref-doi-citation-enricher) |
| **E-Commerce Product Price & Multi-Currency Scraper** | Extracts dynamic prices, multi-currency options, and stock status from JS-rendered e-commerce sites. Optimized | `$5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-dynamic-pricing-meta-extractor) |
| **Robots.txt, Sitemap XML & Meta Robots SEO Checker** | Audit robots.txt, XML sitemaps, and meta robots tags across multiple domains. Uses Playwright to detect dynami | `$4.5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-robots-txt-sitemap-auditor) |
| **OpenAPI, Swagger & REST Endpoint Discovery Scanner** | Extract and audit API endpoints, parameters, authentication, and OpenAPI schemas from rendered single-page app | `$15` | [Open Tool](https://apify.com/risimwell/bulk-rendered-api-endpoint-schema-auditor) |
| **SPF, DKIM, DMARC & MX Email Deliverability Checker** | Audit domain deliverability in batch using Playwright to extract and inspect SPF records, DKIM selectors, DMAR | `$5.5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-email-spf-dkim-dmarc-auditor) |
| **Broken Link, 404 & Redirect Chain Checker** | Audit client-side rendered links, detect broken URLs, track full HTTP and JS redirect chains, and uncover rout | `$3` | [Open Tool](https://apify.com/risimwell/bulk-rendered-broken-link-redirect-chain-auditor) |
| **Headless CMS & Next.js Framework Detector** | Detect modern frontend frameworks (Next.js, Nuxt, Gatsby) and headless CMS (Contentful, Strapi, Sanity) in bul | `$5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-headless-cms-tech-detector) |
| **RSS & Atom Multi-Feed Aggregator & Keyword Scraper** | Aggregate, deduplicate, and filter multiple RSS and Atom XML feeds in bulk. Filter news and content by keyword | `$1.5` | [Open Tool](https://apify.com/risimwell/bulk-rss-atom-multifeed-filter) |
| **WordPress Plugin Directory & Security Audit Scraper** | Audit WordPress plugins in bulk for update frequency, tested compatibility, security indicators, open issues,  | `$5` | [Open Tool](https://apify.com/risimwell/wordpress-plugin-vulnerability-audit) |
| **ProPublica 990 Nonprofit Financials Scraper — No Login** | Extract tax-exempt organization financial metrics, Form 990 filing records, revenue, and NTEE classifications  | `$4` | [Open Tool](https://apify.com/risimwell/propublica-nonprofit-990-extractor) |
| **JSON-LD Schema.org & OpenGraph SEO Validator** | Audit client-side rendered JSON-LD schemas, OpenGraph meta tags, and Twitter Cards across batch URLs using Pla | `$5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-json-ld-schema-auditor) |
| **Open-Meteo Multi-City Weather Forecast API & MCP** | Extracts real-time current weather and 3-day forecasts for any list of cities using Open-Meteo public APIs. | `$2` | [Open Tool](https://apify.com/risimwell/open-meteo-forecast-extractor) |
| **CISA KEV Exploited Vulnerabilities Scraper — No Login** | Parses and filters the official CISA Known Exploited Vulnerabilities (KEV) catalog JSON feed to deliver struct | `$3` | [Open Tool](https://apify.com/risimwell/cisa-kev-alert-streamer) |
| **NIST NVD CVE Vulnerability Scraper — CVSS & CWE API** | Monitor and extract real-time CVE vulnerability data from NIST NVD API v2.0 with filtering by date, severity,  | `$2.5` | [Open Tool](https://apify.com/risimwell/nvd-cve-monitor) |
| **ECB Official Euro Exchange Rates API & Historical Feed** | Extracts daily official foreign exchange reference rates from the European Central Bank (ECB) for multi-curren | `$1.5` | [Open Tool](https://apify.com/risimwell/ecb-exchange-rates-watcher) |
| **Core Web Vitals & PageSpeed Performance Checker** | Audit Core Web Vitals (LCP, CLS, INP, TTFB, FCP) and rendered network metrics across bulk URLs using headless  | `$16` | [Open Tool](https://apify.com/risimwell/bulk-rendered-web-performance-core-web-vitals-crawler) |
| **Shopify Store Apps, Theme & Tech Stack Scraper** | Scans e-commerce websites using headless Playwright browsers to accurately detect Shopify apps, analytics scri | `$18` | [Open Tool](https://apify.com/risimwell/bulk-rendered-shopify-tech-stack-detector) |
| **WCAG 2.1 ADA Website Accessibility Checker (Playwright)** | Audits single-page applications (SPAs) and dynamic web portals in bulk for WCAG 2.1 accessibility violations,  | `$5.5` | [Open Tool](https://apify.com/risimwell/bulk-rendered-spa-accessibility-wcag-auditor) |
| **GDPR Cookie Banner & Consent CMP Vendor Scanner** | Audits websites concurrently using headless browsers to detect deployed Consent Management Platforms (OneTrust | `$13` | [Open Tool](https://apify.com/risimwell/bulk-rendered-cookie-banner-vendor-auditor) |
| **USPTO Patent Maintenance Fee Checker — Patent Status** | Automates USPTO patent maintenance fee lookup, payment windows, and status verification for US patent numbers  | `$5` | [Open Tool](https://apify.com/risimwell/uspto-patent-maintenance-fee-checker) |
| **EUDAMED Medical Device Registry Scraper** | Extract medical device registrations, Basic UDI-DI codes, manufacturer information, compliance certificates, a | `$3` | [Open Tool](https://apify.com/risimwell/eudamed-medical-device-registry-scraper) |
| **NIST NVD CVSS Vulnerability Checker** | Query and fetch latest NIST NVD Common Vulnerabilities and Exposures (CVE) records, CVSS scores, vector string | `$3.5` | [Open Tool](https://apify.com/risimwell/nist-nvd-cvss-vulnerability-checker) |
| **NIST NVD Software Vulnerability Checker** | Automates continuous extraction and scoring of CVE vulnerabilities directly from the NIST NVD API for software | `$2` | [Open Tool](https://apify.com/risimwell/nist-nvd-software-vulnerability-checker) |
| **SEC Form D Funding Scraper — Startup & VC Financing** | Extract SEC Form D and Form D/A filings to track newly funded startups, private placements, offering amounts,  | `$4` | [Open Tool](https://apify.com/risimwell/sec-form-d-funding-scraper) |
| **USPTO Patent Application Publication Scraper** | Automates extraction of USPTO patent application publications via official Open Data API. Ideal for IP lawyers | `$3.5` | [Open Tool](https://apify.com/risimwell/uspto-patent-application-publication-scraper) |
