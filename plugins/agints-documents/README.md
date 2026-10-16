# Big Documents Agent

Part of the Agints "Big [Job] Agent" series, alongside Big Receptionist Agent. Get answers from long contracts, leases, bid packets, and policies, with the page number next to every point so you can check it yourself.

## What's inside

Four skills, each built for one job:

- **Contract Digger:** find the deadlines, fees, and obligations in any contract, with the page for each.
- **Lease Reviewer:** see what a lease will cost you, what you must fix, and every key deadline.
- **Bid Packet Checker:** turn a bid packet into a submission checklist, with the page for each item.
- **Policy Q&A:** get a straight answer to a policy question, with the page that backs it up.

## What it connects to

The skills use the Big Documents Agent connector, a remote service run by the Agints team at `https://docs.agints.com/mcp`. Questions you ask and the documents you choose to work with are sent to that service so it can find the answer and the page. The plugin runs no local code, installs no packages, and sends data nowhere else.

Big Documents works only with documents you have access to. It helps you review; decisions about contracts, leases, and bids stay with you and your advisers.

## Try it

- "Find every renewal deadline in this contract and give me the page for each."
- "Turn this bid packet into a submission checklist with page numbers."

## Install in Claude Code

```
/plugin marketplace add Mikey-Rodriguez/agints-claude-plugins
/plugin install agints-documents@agints
```

## Support

Built and supported by the Agints team: info@agints.com, [agints.com/support](https://agints.com/support/). Learn more at [agints.com/free](https://agints.com/free).
