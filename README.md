# Seng YANG

Software engineer in Vientiane, Laos. I build internal systems for companies and keep them
running: the features, the API connections, who can access what, deployment, and whatever
breaks in production.

Most of my work is back end and platform work in C#/.NET, Node.js and TypeScript, with Vue
and Flutter on the front end, and PostgreSQL or MySQL underneath. I write software, deploy it,
and stay on it while it is in use, so I care more about whether a system survives a year than
whether it looks clever on day one.

## What I am working on

I am going through my older repositories and bringing them up to a standard I would actually
show someone: one clear structure per project, tests for the parts that are expensive to get
wrong, and a README that explains the decisions instead of listing the files. The finished
ones are the four or five at the top of my pinned list.

## Selected repositories

| Repository | What it is |
| --- | --- |
| [BCEL-Payment-gateway-Nodejs](https://github.com/Seng555/BCEL-Payment-gateway-Nodejs) | Dynamic QR payment flow against the BCEL OnePay service, with the bank callback streamed to the browser |
| [Laotel-SMS-gateway-nodejs](https://github.com/Seng555/Laotel-SMS-gateway-nodejs) | SOAP client and CLI for Lao Telecom SMS, top-up and package services |
| [MongoDB-backup-up-to-S3-NodeJS](https://github.com/Seng555/MongoDB-backup-up-to-S3-NodeJS) | Scheduled dump, compress, upload and retention for MongoDB |
| [mux--mongo-api](https://github.com/Seng555/mux--mongo-api) | Go service with registration, login and token authentication over MongoDB |
| [telbiz_ts](https://github.com/Seng555/telbiz_ts) | TypeScript client for the Telbiz SMS and top-up service |

## How I work

- I read the code before changing it, and I keep the behaviour that already works.
- I write the test first when the rule is the kind a mistake would break quietly: an amount, a
  token, a permission check.
- I prefer one boring dependency over three clever ones.
- If something is unfinished, I say so in the README rather than hiding it.

## Contact

- Email: eeyang5@gmail.com
- Portfolio: https://github.com/Seng555
- Based in Vientiane, Laos (UTC+7). I work remotely and I am open to teams outside Laos.
