## context
- /clear 
- /compact
- subagent ... context is composed by agent

## gist of claude code
- /init --> start reflection on the codebase
- playwirght mcp tools --> browser automation tools
- mCP -> AI tools integrations
- cursor rules directory 
- spec driven design
- ```npx playwright codegen https://```

## essential commands
- /usage
- /cost --> if using api key
- /model --> check which model we use?
- /agents ... create subagent, extpert assistant to handle subtask
- /config ... example remove auto compact?
- custom slash command ... use skills
    - .claude/skills/SKILLS.md

## extending claude with MCP
- mcp is tooling
- what happen when we want to change model?
- extra level of indirection
- MCP:
    - host -> claude code
    - server -> gateway to tools
    - client -> ada di host, connect ke server
- MCP can host local or remote
- /mcp add name - command
- bloated context window
- inspect context
- cloudflare code mode, write tools instead
- plugins:
    - subagent
    - mcp
    - skills

## automating development

## subagent