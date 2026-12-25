# pSheets for ChatGPT and Codex

Say what you need and get a spreadsheet with a link: change it together, live, in any browser. No account, end-to-end encrypted. <https://psheets.fyi>

Needs [Node.js](https://nodejs.org) and the ChatGPT desktop app or Codex. It does not run on chatgpt.com, because it works on your computer: that way the server cannot read your sheets.

**Easiest:** paste this into a chat in the ChatGPT desktop app and allow it:

> Add the marketplace repo MatthiasKainer/psheets-plugin and add the psheets plugin

**With Codex installed,** in a terminal:

```sh
codex plugin marketplace add MatthiasKainer/psheets-plugin
codex plugin add psheets@psheets
```

Then start a new chat (choose Work if you see Chat and Work; if pSheets is not there, restart the app) and write: "Make a budget for our move in pSheets, 3,000 euros at most."
