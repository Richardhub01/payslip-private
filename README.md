# PaySlip Private

Pay a small team through AnomaPay without workers seeing each other's salaries.
Built for the BNB Chain Privacy Hackathon (AnomaPay track).

Live site: https://payslip-private.vercel.app

## How it uses AnomaPay
- Each worker creates an AnomaPay request link (USDC on BNB Chain) and sends it to the employer once.
- The site reads the worker's Pay Address from that link and makes a new link with their salary.
- The employer opens it and approves the payment inside AnomaPay.
- It explains in plain words what stays private and what doesn't.

## Try it
Press **Load sample team**. The demo worker has a real 1 USDC link to the developer's test account,
so you can see AnomaPay open. Approving it spends real money, so please don't pay.

## What it does
- Keeps a team list in the browser (localStorage). There is no server.
- Builds an AnomaPay payment link (USDC on BNB Chain) for each worker.
- Suggests a round top-up amount so deposits don't mirror the payroll total.
- Records what the employer marks as paid, and creates a payslip image.

## Run it
Open `index.html` in a browser. To publish it, upload this folder to Vercel or GitHub Pages.
Fonts load from jsDelivr.

## How the link works
`https://anomapay.app/personal/pay/` + base58(135-byte Pay Address + `bsc:usdc|amount`).
This was worked out from real request links, not from official AnomaPay documentation,
so it could change.

## Limits
- "Marked as paid" is not verified onchain.
- Deposits into and withdrawals out of AnomaPay are visible.
- A completed real payment has not been tested yet.

Built with AI assistance.
