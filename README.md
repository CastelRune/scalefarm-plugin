# ScaleFarm

Find what to change in your website, app or Shopify store, have it built, and see what it did.

ScaleFarm looks after a product. It reads how people use it, recommends changes with the evidence behind each one, builds the changes you choose, and measures what they did. This plugin brings it into your conversations with Claude.

## What is inside

- **The ScaleFarm connector**, which gives Claude access to your ScaleFarm account.
- **A skill, `what-next`**, which tells Claude how to use it: where to begin, how to present a recommendation and how certain it is, and what to tell you before a change is built.

## Set it up

1. Add the plugin.
2. Connect ScaleFarm. In the Claude app, open the plugin's page and look under **Connectors**. In Claude Code, type `/mcp`.
3. Sign in to ScaleFarm, or create an account on the way.

If you already added the ScaleFarm connector, it is the same one: you have nothing to connect again.

On a Team or Enterprise plan, an owner of the organization adds the connector first.

## Things to ask

- "What did ScaleFarm find this week, and what should I fix first?"
- "Build that recommendation, and tell me when it is ready to review."
- "Which of my changes worked, and which did not?"
- "Show me the ScaleFarm example", if you have no product connected yet.

## What it can do, and what stays with you

- Claude can read your reports, recommendations, tracking plan and results.
- When you ask, it can start an analysis, have a change built, stop a build, or dismiss a recommendation. Analyses and builds use raindrops, ScaleFarm's credits.
- A change goes live when you press the button on ScaleFarm. If you turned on Autonomous farm for a project, changes there go live without a review, and Claude tells you before it starts one.
- The plugin cannot turn Autonomous farm on, buy anything or delete a project.

## Data

The plugin is made of text files. It runs no code on your computer and stores nothing itself.

When Claude uses ScaleFarm, it sends the request to `https://scalefarm.io/mcp`: the action, the project and recommendation it is about, and the reason you give when you dismiss a recommendation. ScaleFarm answers with what your account holds. It does not receive your conversation. It contacts no other service.

See the [privacy policy](https://scalefarm.io/privacy) and the [terms of use](https://scalefarm.io/terms).

## If something does not work

- **Claude does not see your projects**: check that ScaleFarm is connected, as in "Set it up", then ask again in a new conversation.
- **You have no project yet**: connect a product at [scalefarm.io](https://scalefarm.io), or ask for the example.
- **Anything else**: [scalefarm.io/support](https://scalefarm.io/support), or hello@scalefarm.io.

Made by Tellter, the company behind [ScaleFarm](https://scalefarm.io).
