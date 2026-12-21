# Mirra

Mirra looks after a business website: how fast it is, whether Google and AI assistants find it, whether it is safe, and what turns visitors into customers. This plugin brings Mirra into Claude. Ask in plain words, read the answer in the chat, and approve each change before it happens.

## What you can ask

- "Audit my site." Claude checks speed on a phone, runs a security check, reads your brand and says what to fix first.
- "What's new on my site?" Alerts come first, then the decisions waiting for you, shown as before and after, then results.
- "How often do ChatGPT and Perplexity mention us, and who do they name instead?"
- "Start an A/B test on my homepage headline."
- "Plan my social posts for this week." Claude drafts them in your voice and schedules the ones you approve.
- "Redesign my homepage in three styles." You get a preview link for each.

## What's in it

- **mirra-start** audits a site and adds it to the Mirra products you choose.
- **mirra-daily** goes through what's new and takes decisions one at a time.
- **mirra-socials** plans, writes, schedules and reviews social posts.
- **mirra-transform** redesigns a page and saves every change as a version you can go back to.

All four use one server, `https://app.mirra.page/api/mcp`. The plugin runs no code on your computer and has no hooks.

## Set it up

You need a Mirra account, which you can create while connecting. Install the plugin, type `/mcp`, pick **mirra** and sign in in your browser. Choose the workspace, and keep **Add your sites to Mirra products** ticked if Claude may make changes. Untick it for reading only.

Social posts need Mirra Socials on your account, and your social accounts connected in the Mirra app.

## Changes and your data

Reading never changes anything. Tools that change, publish or delete something are marked, so Claude can ask you first. If you pay for a plan or a design, you do it yourself in your browser.

Mirra receives what each tool needs, such as a site address or the text of a post you asked for. It never receives the rest of your chat. To disconnect, open **Settings**, **Connections**, **Connected apps** in Mirra and press **Remove**. The [privacy policy](https://mirra.page/privacy) covers what is kept and for how long.

## If something goes wrong

- **A tool is missing.** The connection is older than the tool. Type `/mcp`, pick **mirra** and choose **Reconnect**.
- **Claude can read but not change anything.** The connection is read only. Remove it, connect again and keep the box ticked.
- **A new site has no search results yet.** They appear when its first crawl finishes.

Guide and full tool list: [mirra.page/docs/assistants/mcp](https://mirra.page/docs/assistants/mcp). Help: hello@mirratech.co.
