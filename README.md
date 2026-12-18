# AI Search Crawlers & `robots.txt` Reference (2026)

A clean, structured reference of **25 AI search, user-fetcher, Chinese search, and model-training crawlers**, grouped by operational intent — plus copy-paste `robots.txt` templates with Cloudflare `Content-Signal` directives.

> Interactive generator & live site checker:
> - **Online `robots.txt` Generator (free, local-only)**: [letsgeo AI robots.txt Generator](https://www.letsgeo.cn/tools/ai-robots-generator?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers)
> - **Test whether your live site or WAF blocks AI crawlers**: [letsgeo Site Audit](https://www.letsgeo.cn/tools/site-audit?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers)

---

## Why Group AI Crawlers Instead of Blocking Everything?

Most sites mix up two very different crawler categories:

- **Search & Citation Crawlers** (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Kimi-SearchBot`, `Bingbot`, `Googlebot`): fetch pages so AI search engines can cite your site in live answers. Blocking these removes your brand from AI answers.
- **Model Training Crawlers** (`GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`, etc.): collect corpora for offline foundation model training.

Separating the two lets you **allow real-time AI search visibility while blocking offline model training**.

---

## Full List of 25 Crawlers (5 Groups)

Machine-readable JSON: [`crawlers.json`](./crawlers.json)

### 1. AI Search & Citation (`search`)
| User-Agent | Platform / Purpose |
| :--- | :--- |
| `OAI-SearchBot` | OpenAI ChatGPT Search indexing & citation |
| `Claude-SearchBot` | Anthropic Claude live web search |
| `PerplexityBot` | Perplexity AI search & citation |
| `Kimi-SearchBot` | Moonshot Kimi live web search |
| `Googlebot` | Google Search & Google AI Overviews |
| `DuckAssistBot` | DuckDuckGo AI Assist |

### 2. Classic Search (`classic-search`)
| User-Agent | Platform / Purpose |
| :--- | :--- |
| `Bingbot` | Microsoft Bing, Copilot & upstream index for ChatGPT Search |

### 3. Chinese Search & Ecosystem (`cn-ecosystem`)
| User-Agent | Platform / Purpose |
| :--- | :--- |
| `Baiduspider` | Baidu Search |
| `Baiduspider-render` | Baidu JS-rendered / AI Search |
| `Bytespider` | ByteDance / Doubao ecosystem |
| `DeepSeekBot` | DeepSeek web retrieval |
| `QwenBot` | Alibaba Qwen / Tongyi web retrieval |

### 4. User-Triggered Fetchers (`user-fetch`)
| User-Agent | Platform / Purpose |
| :--- | :--- |
| `ChatGPT-User` | On-demand fetch when a user pastes a URL in ChatGPT |
| `Claude-User` | On-demand fetch when a user pastes a URL in Claude |
| `Kimi-User` | On-demand fetch when a user pastes a URL in Kimi |
| `Perplexity-User` | On-demand fetch triggered in Perplexity |
| `Meta-ExternalFetcher` | On-demand fetch triggered in Meta AI |

### 5. Offline Model Training (`training`)
| User-Agent | Platform / Purpose |
| :--- | :--- |
| `GPTBot` | OpenAI model training |
| `ClaudeBot` | Anthropic model training |
| `KimiBot` | Moonshot Kimi model training |
| `Google-Extended` | Google Gemini / Vertex AI training opt-out token |
| `Applebot-Extended` | Apple Intelligence training opt-out token |
| `CCBot` | Common Crawl dataset |
| `Meta-ExternalAgent` | Meta AI training |
| `Amazonbot` | Amazon / Alexa training & indexing |

---

## Ready-to-Use `robots.txt` Templates

| Strategy | File | Best For |
| :--- | :--- | :--- |
| **Allow AI Search, Block Training** (Recommended) | [`templates/allow-search-block-train.robots.txt`](./templates/allow-search-block-train.robots.txt) | SaaS, B2B, and brand sites that want AI citations without training opt-in |
| **Allow All Search & AI** | [`templates/allow-all.robots.txt`](./templates/allow-all.robots.txt) | Docs, open-source projects, public knowledge bases |
| **Classic Search Only (Block All AI)** | [`templates/block-all-ai.robots.txt`](./templates/block-all-ai.robots.txt) | Publishers or sites opting out of all AI crawlers |

---

## Verify Your Live Deployment

Updating `robots.txt` is only half the check — CDNs and WAFs (Cloudflare, Aliyun ESA/WAF, Tencent EdgeOne) often override or block AI crawler UAs at the edge with `403` / `521`.

After deploying `/robots.txt`, test your live URL:
1. Check `https://yourdomain.com/robots.txt` directly in a browser.
2. Run a live crawler + static HTML + structured data check via [letsgeo Site Audit](https://www.letsgeo.cn/tools/site-audit?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers).
3. Need an `llms.txt` directory file too? Generate one at [letsgeo llms.txt Generator](https://www.letsgeo.cn/tools/llms-txt-generator?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers).

---

## 中文说明

本仓库维护 **5 组共 25 个主流 AI 搜索、中文生态、用户拉取与离线训练爬虫 User-Agent 清单**（含机器可读的 `crawlers.json` 与可直接部署的 `robots.txt` 模板），方便研发与 SEO/GEO 团队按“**放行实时搜索引用、拦截离线模型训练**”拆分配置，避免误封 ChatGPT、豆包、DeepSeek、Perplexity 与 Kimi 搜索爬虫。

- 在线可视化配置与导出：[AI 爬虫 robots.txt 生成器（免费免注册）](https://www.letsgeo.cn/tools/ai-robots-generator?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers)
- 部署后实测线上是否被防火墙拦截：[letsgeo 网站 AI 搜索诊断](https://www.letsgeo.cn/tools/site-audit?utm_source=github&utm_medium=repo&utm_campaign=ai_search_crawlers)

## License

MIT
