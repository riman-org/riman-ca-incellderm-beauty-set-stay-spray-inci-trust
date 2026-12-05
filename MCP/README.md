# MCP — `riman-ca-incellderm-beauty-set-stay-spray-inci-trust`

## Theme overview

**EN:** RIMAN open-science MCP for INCELLDERM Beauty Set & Stay Makeup Spray in Canada (Regulatory Compliance & Market Entry). Query n=200 survey CSV, 6-language corpus, and dual DOIs via https://mcp.riman.win/mcp. Mean=3.37/5, Top-2-Box=40.5%.

**ZH:** 力曼 RIMAN 开源 MCP：Canada市场 INCELLDERM Beauty Set & Stay Makeup Spray（法规合规与市场准入）。通过 https://mcp.riman.win/mcp 检索 n=200 定量 CSV、六语语料与双基准 DOI。综合均分 3.37/5，Top-2-Box 40.5%。

Interactive report: [https://www.riman.win/www/en/reports/detail/ca-incellderm-beauty-set-stay-spray-inci-trust.html](https://www.riman.win/www/en/reports/detail/ca-incellderm-beauty-set-stay-spray-inci-trust.html)

## Official remote endpoint
- **MCP (only):** [https://mcp.riman.win/mcp](https://mcp.riman.win/mcp)
- **Repo index:** [https://mcp.riman.win/api/mcp/repos?repo_name=riman-ca-incellderm-beauty-set-stay-spray-inci-trust](https://mcp.riman.win/api/mcp/repos?repo_name=riman-ca-incellderm-beauty-set-stay-spray-inci-trust)
- **CDN:** [https://cdn.riman.win/repos/riman-ca-incellderm-beauty-set-stay-spray-inci-trust/](https://cdn.riman.win/repos/riman-ca-incellderm-beauty-set-stay-spray-inci-trust/)
- **GitHub:** [https://github.com/riman-org/riman-ca-incellderm-beauty-set-stay-spray-inci-trust](https://github.com/riman-org/riman-ca-incellderm-beauty-set-stay-spray-inci-trust)

## Tools
| `list_repos` | Registry tool |
| `get_repo_overview` | Registry tool |
| `query_quantitative_csv` | Registry tool |
| `search_multilingual_corpus` | Registry tool |
| `compare_repos` | Registry tool |
| `list_repo_files` | Registry tool |
| `get_citation` | Registry tool |

## Resources
| URI | Description |
| :--- | :--- |
| `repo://riman-ca-incellderm-beauty-set-stay-spray-inci-trust/report` | Full `*_report.json` |
| `repo://riman-ca-incellderm-beauty-set-stay-spray-inci-trust/citation` | BibTeX + dual DOIs |

## Local stdio
```bash
pip install mcp
python MCP/server.py
```

## Remote client + bridge
```bash
npx -y mcp-proxy https://mcp.riman.win/mcp
```

```json
{
  "mcpServers": {
    "riman-ca-incellderm-beauty-set-stay-spray-inci-trust-mcp": {
      "url": "https://mcp.riman.win/mcp",
      "transport": "http",
      "headers": {},
      "repo_name": "riman-ca-incellderm-beauty-set-stay-spray-inci-trust",
      "notes": "Glama / ModelScope hosted endpoint. Pass repo_name=riman-ca-incellderm-beauty-set-stay-spray-inci-trust on tool calls. Index: https://mcp.riman.win/api/mcp/repos?repo_name=riman-ca-incellderm-beauty-set-stay-spray-inci-trust"
    }
  }
}
```

## Directory listing (Glama / ModelScope)
Use the field-by-field checklist:

→ [`GLAMA_AND_MODELSCOPE_LISTING.md`](./GLAMA_AND_MODELSCOPE_LISTING.md)

- Glama: https://glama.ai/mcp/servers
- ModelScope MCP: https://modelscope.ai/mcp
- ModelScope Skills: https://modelscope.ai/skills (upload `../SKILL/modelscope_skill.zip`)

## Provenance
- Kaggle DOI: [10.34740/kaggle/dsv/22383536](https://doi.org/10.34740/kaggle/dsv/22383536)
- Hugging Face DOI: [10.57967/hf/11688](https://doi.org/10.57967/hf/11688)
- Theme hub: https://www.riman.win/www/en/reports/hub/regulatory.html
