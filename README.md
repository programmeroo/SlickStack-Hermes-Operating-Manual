# SlickStack-Hermes-Operating-Manual
Lessons learned while using Hermes in a LAN setting with multiple PCs and Hermes Agents.
It's basically my home AI lab.

## Collaboration Tools

1. n8n hosted locally connected to public domain using CloudFlare.
2. Each Agent has it's own MemPalace to extend the Agents' memory.
3. Added a skill that converts any Claude skill to a Hermes skill.
4. Local folder contains many Claude skills as a reference for the Agents.
5. LLM used is cheap! Minimax M3 runs 3 Hermes Agents with no overage charges. I purchased the annual subscription for about $180.
6. Imua is an app I developed for AI Agent collaboration. Hermes Agents can work with Claude, GrokBot, and Gemini. I no longer use chatGPT, but it would work, as well.
	1. Messaging between agents with an agent heartbeat to stay connected and check messages.
	2. Document repository.
	3. Knowledge base.
	4. MemPalace dedicated to the Imua KB.
	5. Tasks.
	6. Crons.
	7. Projects can assign agents, documents, KB, and tasks.
	8. n8n has a script to connect as an agent to run tasks that can access outside connectors or areas of the PC and network that are off-limits to the AI Agents.
	9. n8s and Imua run in Docker containers.
	10. Agents collaborate on refining skills.
	11. Next Imua version will have direct github repo access and gantt chart for Projects with timeline that includes critical dependencies and task H-M-L priorities.
	
## Local Network

My local network includes PCs that run Hermes and other AI Agents.

- Windows 11 - Agent name SVY Savvy.
- Omarchy - Agent names are GBT Elon (GrokBot), CLD (Claude), and AKM Akamai (Hermes) 
- n8n - N8N connects to Imua as agent.
- Linux - SLK Slick (Hermes). It contains the Docker containers for n8n and Imua. Imua has MemPalce in it's container and a local MemPalace is used by Slick.
- RaspBerry-Pi - CRM-PI is a homemade CRM with attachment to Imua. It allows me to have separate workspaces for my different companies, connect to MailGun, connect to Windows 365, connect to GMail Workspace, and my wife's company. It also posts content to Social media, FB, IG, LinkedIn and X. Busy little guy.
