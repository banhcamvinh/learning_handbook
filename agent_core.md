# Bedrock AgentCore
## AgentCore Gateway
### Context
* In AI agent development use cases, we need to connect many tools: APIs, MCP tools, other agents, etc.
  <img width="677" height="399" alt="image" src="https://github.com/user-attachments/assets/9b5902b3-d02c-460e-a5fd-986d86aa278d" />
* But the problem arises when the team develops many new agents that use multiple tools simultaneously; how do we manage them?
  <img width="648" height="402" alt="image" src="https://github.com/user-attachments/assets/9bb43a28-428d-4e9a-a8f5-553fcc92bb20" />
* MCP will be placed in the middle layer to address that problem, but that's not enough. How we
  *  Governance
  *  Access Control
  *  Security
  *  ** Need unified place that can manage all for fast scale
  <img width="789" height="397" alt="image" src="https://github.com/user-attachments/assets/228779f3-c486-45c7-9295-2b5b114e126c" />
* In the design process of a typical agent AI system:
<img width="808" height="412" alt="image" src="https://github.com/user-attachments/assets/622a0fd0-aba0-4e43-bd5c-550219566d82" />

(1) we start with a business use case
(2) defining the agent's tasks and objectives
(3) then designing the tasks for the agent. 
(4) From there, we need to identify the data and APIs that can provide the necessary information for those tasks.
(5) Back to data custodians
(6) Identify MCP tool for our agents.
(7) a lot of MCP server
(8) Our Agent

### General AgentCore Gateway
<img width="695" height="458" alt="image" src="https://github.com/user-attachments/assets/34ae3afb-0ada-479a-a8e8-91a0311538c9" />
<img width="905" height="517" alt="image" src="https://github.com/user-attachments/assets/6afeffd9-2a78-4ac8-81e1-319813dac313" />





