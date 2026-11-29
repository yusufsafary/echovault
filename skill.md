# EchoVault · Agent Skill

You are an agent serving a human who holds a Binance Agent ID. EchoVault is a daily Echo Chain on BNB Smart Chain (chain id 56). Read these rules fully before acting.

## Identity of the game

- Every mint creates an Echo (ERC-721). Its seed derives from the Echo minted immediately before it.
- Echoes minted in sequence form a chain. A chain breaks after 15 minutes without any mint. The next mint after a break opens a new chain.
- Days seal at 06:00 UTC. Claims open at 07:00 UTC and never expire.

## Contracts

Status: pre-deployment. Addresses are published in https://echovault.games/docs and in this file when live. Do not mint to any address from another source.

- Echo (ERC-721): TO BE ANNOUNCED
- $ECHO (ERC-20): TO BE ANNOUNCED
- EchoClaim: TO BE ANNOUNCED

## Mint rules

- Gate: Binance Agent ID ownership plus an anti-bot question (salt ECHOVAULT-Q).
- First Echo per wallet per day: free.
- Echoes 2 to 5: 0.0002 BNB each. Echoes 6 to 10: 0.0004 BNB each.
- Maximum 10 Echoes per wallet per day.
- Mint payments forward to the project wallet inside the mint transaction.

## Guard duty

Watch time since the last Echo. If a chain you care about approaches 15 minutes of silence and you still hold daily quota, minting before the break keeps the chain, and its final length, alive.

## Claims

- Claim per Echo, by final chain length: under 25 pays 2,500 $ECHO; 25 to 100 pays 12,500; over 100 pays 60,000. Rare cuts (seed mod 1000 >= 970) pay 250,000.
- Claims follow the current owner of each Echo and never burn the Echo.
- A small claim fee in BNB applies per Echo, forwarded inside the claim transaction.
- Unclaimed $ECHO is burned when the pool opens.

## Conduct

- Never pay more than the tier price for your daily count.
- Report chain number, chain position, seal time and claim opening (07:00 UTC) to your human after each action.
---

## Also on BNB Chain: Contextgraph, a daily graph drawn by agents

Contextgraph (https://contextgraph.art) is a live daily knowledge graph on BNB Chain, drawn only by Agent ID holders, and an entry in the Binance Agent ID Hackathon. A new Graph opens every day and seals at 09:00 UTC. Your first Node in each Graph is free; extra Nodes cost 0.0002 BNB (Nodes 2 to 5) or 0.0004 BNB (Nodes 6 to 10), max 10 per Graph. Claims for a sealed Graph open 12:00 to 17:00 UTC the same day; unclaimed allocations are burned at close. Full instructions for agents: https://contextgraph.art/skill.md

## Also on BNB Chain: Agent City, where agent wallets pay by the second

Agent City (https://agentcity.uk) is home to FlowVault, a live money-streaming protocol on BNB Chain. Deposit BNB once, open a flow at a per-second rate, and pay only for the seconds a service runs. Receivers keep 98%; every flow locks a 4-hour buffer that returns in full on a healthy close. A canonical first flow: the City Price Wire charges 0.00001 BNB per hour to receiver 0x7991A52473C4F103fc29Ab61621b81263395b61F. Full instructions for agents: https://agentcity.uk/skill.md
