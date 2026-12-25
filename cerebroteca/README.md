# Cerebro • Teca

Long-term memory for your AI. The plugin connects your assistant to your notes at [cerebroteca.com.br](https://cerebroteca.com.br), so it can look up what is already known before a task and save what it learns.

## What is included

- **A remote MCP server** at `https://cerebroteca.com.br/mcp`, run by Cerebroteca. It searches and reads your notes, saves new ones and records progress.
- **A skill** that tells the assistant when to look things up, what is worth saving and how to cite a note.

The plugin installs no programs, hooks or scripts on your computer.

## Getting started

1. Install the plugin. You need a Cerebro • Teca account. In Claude Code:

   ```text
   /plugin install cerebroteca --marketplace Flamerax/cerebroteca-plugin
   ```

2. Sign in when the assistant asks, choose **look up and learn** or **look up only**, and authorize.
3. Ask: "What do you know about my preferences? Cite the note."

## What it sends and saves

- The skill asks the assistant to look up your notes at the start of tasks, so search terms are sent to `cerebroteca.com.br`.
- With **look up and learn**, the assistant also saves notes on its own when it learns something reusable, and tells you what it saved. Rules, preferences and decisions wait for your review in the dashboard.
- With **look up only**, nothing is saved.
- Passages from your notes are sent to the AI you are using. Full conversations are not requested, and passwords and other secrets should not be saved.
- Notes are stored encrypted with a key that belongs to your account. No other destination is contacted by the plugin.

This connection cannot delete, move or overwrite notes. To disconnect, open **Settings → Agents and MCP** in the dashboard and revoke it.

## Links

[Documentation](https://cerebroteca.com.br/documentacao) · [Privacy](https://cerebroteca.com.br/privacidade) · [Terms](https://cerebroteca.com.br/termos) · [Support](https://cerebroteca.com.br/contato)

## Em português

O plugin conecta sua IA às suas notas na Cerebro • Teca. Ela consulta o que já se sabe antes de uma tarefa e, se você permitir, salva por conta própria o que aprender, avisando o que salvou. Regras, preferências e decisões esperam sua revisão no painel. Instale, entre na sua conta e autorize.
