# Multi-Agent System

| Agent | Controls |
|---|---|
| Reformer | fuel_gas, steam_flow |
| Synthesis | h2, co, cooling, compressor, purge, recycle |
| Purification | reflux, reboiler_duty |
| Supervisory | All 13 (overrides) + 4 MCP tools |

SupervisoryAgent.merge_actions() resolves conflicts.
