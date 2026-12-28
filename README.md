# ScaleFarm

ScaleFarm looks after your product, from SaaS to e-commerce websites.

It reads how people use it, recommends changes with the evidence behind each one, builds the changes you choose, and measures what they did. This plugin brings it into your conversations with Claude.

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

## What it can do in your name

The ScaleFarm connector has thirteen tools. Eight only read your ScaleFarm account: `list_projects`, `get_project_status`, `get_report`, `list_recommendations`, `get_recommendation`, `get_results`, `get_tracking_plan` and `show_example`.

The other five act for you, when you ask:

| Tool                     | What it does in your name                                                                                                                                                                                                                                                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `build_recommendation`   | **Writes to your code or your store.** On GitHub, it pushes a new branch to your repository and opens a draft pull request. On Shopify, it makes a hidden copy of your theme and writes the change there. It spends raindrops, ScaleFarm's credits. If you turned on Autonomous farm for the project, the change then **goes live without a review**. |
| `merge_change`           | **Publishes a change to your live product.** It merges the pull request into your repository, or makes the new theme the live theme of your store. It is accepted only if you turned on Autonomous farm for the project. Otherwise it changes nothing, and gives you the page where you can publish the change yourself.                              |
| `start_analysis`         | Has ScaleFarm analyze your product's data now. It spends raindrops. It changes nothing in your product.                                                                                                                                                                                                                                               |
| `stop_build`             | Cancels a build in progress, and drops what was being written.                                                                                                                                                                                                                                                                                        |
| `dismiss_recommendation` | Sets a recommendation aside for 30 days, and records the reason you give.                                                                                                                                                                                                                                                                             |

In plain words:

- **Publish**: yes. `merge_change` puts a change live, and so does `build_recommendation` where Autonomous farm is on. Autonomous farm is off unless you turn it on, in your project's settings on ScaleFarm. Where it is off, a change goes live only when you put it live yourself, with the button on ScaleFarm or on GitHub or Shopify.
- **Send**: the tools send no message for you. When an analysis or a change is ready, or a change went live by itself, ScaleFarm emails the members of your own ScaleFarm account, unless you turned these emails off. GitHub may notify the people who follow your repository of a new pull request.
- **Delete**: no tool deletes a project, a repository, a store or your live theme. `stop_build` drops an unfinished change. ScaleFarm deletes the theme copies it made itself once they are no longer needed. A change can remove or rewrite lines of your code or theme, and you can see which ones on its page.
- **Pay**: no tool makes a payment, buys credits or changes your plan. `build_recommendation` and `start_analysis` spend raindrops that are already on your account.
- **Change access**: no tool invites or removes anyone, changes a permission, or turns Autonomous farm on. Signing in gives Claude access to your ScaleFarm account until you disconnect it.

## Data

The plugin is made of text files. It runs no code on your computer and stores nothing itself.

When Claude uses ScaleFarm, it sends the request to `https://scalefarm.io/mcp`: the action, the project and recommendation it is about, and the reason you give when you dismiss a recommendation. ScaleFarm answers with what your account holds. It does not receive your conversation. The plugin contacts no other service. ScaleFarm itself works with the GitHub repository, the Shopify store and the analytics you connected to it.

See the [privacy policy](https://scalefarm.io/privacy) and the [terms of use](https://scalefarm.io/terms).

## If something does not work

- **Claude does not see your projects**: check that ScaleFarm is connected, as in "Set it up", then ask again in a new conversation.
- **You have no project yet**: connect a product at [scalefarm.io](https://scalefarm.io), or ask for the example.
- **Anything else**: [scalefarm.io/support](https://scalefarm.io/support), or hello@scalefarm.io.

Made by Tellter, the company behind [ScaleFarm](https://scalefarm.io).
