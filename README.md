# First Line: IT helpdesk assistant

A first-line support chat built with [AI Connect](https://github.com/tensorpass/aiconnect).

## What it does
- Looks up fixes for printer, network, email and performance problems.
- Guides the user one step at a time.
- Logs a ticket when the fix fails, only after the user approves it.

It is a single HTML file with no server. Tickets stay in the browser's local storage, so this is a demo and not a real ticketing system.

## Run it
    npx serve .

Open the address shown. Connect an AI account with the AI Wallet extension or OpenRouter. Usage counts against your own account.

## Test
1. Ask "My printer will not print".
2. Say the steps did not work and ask to log a ticket.
3. Approve the card and check the ticket list.
