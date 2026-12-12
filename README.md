# NordPass vs 1Password: Which Costs Less After Renewal, Is the Free Plan Enough, and How Do Family Seats Compare? (Full Plan Table, Three-Year Totals, Refund Terms)

NordPass is cheaper at every tier and the only one of the two with a permanent free plan. Premium runs **$1.99/month for the first 12 months of a 1-year plan, billed $23.88 against a $35.88 list price**, while 1Password Individual is **$2.99/month for the first year and $3.99/month after that**. The extra money buys things NordPass doesn't offer on any personal plan: Travel Mode, sharing with people who don't use the app, the 128-bit Secret Key, and command-line developer tools.

What follows covers the full NordPass plan lineup, what three years actually costs on each side, what the free tier really limits, and where 1Password is the better buy despite the price.

> **Quick pick:** one person who wants the lowest first-year price, or a free tier to stay on for a while, should take NordPass Premium at $1.99/month for the first 12 months. 👉 [Check NordPass plan prices and the current offer](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
>
> Need Travel Mode, sharing with non-users, or SSH and CLI workflows? 1Password is worth the $2.99/month first-year price.

## Every NordPass plan, with prices

| Plan | What you get | Price and billing | Who it fits | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Unlimited password storage, autosave, autofill, sync, multi-factor auth. One active session at a time. No sharing, attachments, Password Health or breach scanning | $0, no end date | Testing on a single device | [Use the NordPass free plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Premium** | Adds Password Health, Data Breach Scanner, 3GB encrypted storage (40MB per file), item sharing, email masking, Emergency Access, several devices signed in at once | $1.99/mo for the first 12 months of a 1-year plan ($23.88; list $35.88/yr). 1- or 2-year billing only | Most individuals | [Get NordPass Premium](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Family** | 6 user accounts, each with its own encrypted vault | $3.69/mo for the first 12 months ($44.28) | Households of up to six | [Get NordPass Family](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Teams** | Admin panel, policies, activity log, item sharing, Google Workspace SSO. Sold only as a 10-user pack | $1.99/user/mo on a 1-year plan | Small teams filling 10 seats | [Get NordPass Teams](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Business** | Teams plus group-based sharing, folder sharing, password health and breach monitoring for one domain, Vanta integration. 5-user minimum | $3.99/user/mo on a 1-year plan | Companies without an Okta or Entra ID requirement | [Get NordPass Business](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Enterprise** | Business plus Okta, Entra ID and AD FS single sign-on, provisioning, network allowlist, activity log API, SIEM feeds. 5-user minimum | $5.99/user/mo on a 1-year plan | Organisations that need SSO | [Get NordPass Enterprise](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |

Two things the pricing page leaves out. Personal plans are prepaid for one or two years, since monthly billing exists only on business plans. And the page doesn't print a renewal price for any tier, so the number that matters in year two only appears on the checkout screen. NordPass's subscription terms add that renewals are charged 14 days before the new period starts, which is when a reminder with the then-current price goes out.

## What three years actually costs

1Password's first-year discount is temporary by design. Individual is $35.88 in year one, then $47.88 a year at the regular $3.99/month rate, which comes to roughly **$131.64 over three years**. NordPass Premium on the 1-year route is $23.88 in year one and $35.88 a year after that, roughly **$95.64 over three years** if the renewal lands at the list price shown on the page. That's about $36 apart.

|  | First year | Years 2–3 | Three-year total |
| --- | --- | --- | --- |
| NordPass Premium (1-year plan) | $23.88 | $35.88/yr | ~$95.64 |
| 1Password Individual | $35.88 | $47.88/yr | ~$131.64 |
| NordPass Family | $44.28 | not listed on the pricing page | not calculated |
| 1Password Families | $53.88 | $71.88/yr | ~$197.64 |

The 1Password promo has conditions worth knowing before you count on $2.99. It applies to new customers who subscribe directly on 1Password.com and pay annually, and it does not apply to subscriptions bought through Google Play or the App Store. Buy through your phone and you pay the regular rate from day one.

Refunds differ more sharply than prices. NordPass offers a 30-day money-back guarantee, limited to the initial purchase, so a renewal charge isn't covered. 1Password's terms state that paid amounts are non-refundable, with requests considered case by case. If there's a real chance you'll change your mind in the first month, that gap matters more than the $9 difference in year one.

👉 [See the NordPass first-year price and the 30-day refund terms](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## The free plan is usable, with one limit that decides it

NordPass's free tier stores unlimited passwords and does autosave, autofill, sync and multi-factor authentication for as long as you want. The catch is **one active session at a time**: sign in on your phone and the laptop session ends. Sharing, file attachments, email masking, Password Health and the Data Breach Scanner are all paid-only.

1Password has no free tier at all, just a 14-day trial that doesn't ask for a card.

For a single person with one main device, the free plan may be enough indefinitely. A practical route is to run NordPass free for a week or two, then upgrade the moment you need a second device signed in or want breach alerts on the accounts that matter. Premium is $23.88 for the first year, so the upgrade decision isn't expensive to defer.

👉 [Start on the NordPass free plan and upgrade when you need a second device](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## Encryption: two strong designs, no clear winner

NordPass encrypts vaults with XChaCha20. Your master password goes through Argon2id with a 16-byte salt to derive a Master Key, which then decrypts a private key stored on the device.

1Password uses AES-GCM-256, strengthens the account password with PBKDF2-HMAC-SHA256, and adds a second factor in the form of a **34-character Secret Key with 128 bits of entropy**. The Secret Key is combined with your password to encrypt data, is never sent to 1Password's servers, and lives on signed-in devices and in your Emergency Kit. Sign-in uses the SRP protocol, so the password itself isn't transmitted.

Some reviews hand NordPass the edge for using a newer algorithm. XChaCha20 and AES-GCM-256 are both accepted as strong, and no independent testing shows one is harder to break than the other. The practical difference is the Secret Key: a stolen copy of a 1Password vault can't be opened by guessing the account password alone, because the attacker doesn't have the second secret.

On audits, NordPass passed SOC 2 Type 2 in December 2023, SOC 2 Type 1 in June 2022, and received ISO/IEC 27001:2017 certification in 2024. Both vendors say they commission third-party audits and run bug bounty programmes.

## Features that actually separate them

| Task | NordPass | 1Password |
| --- | --- | --- |
| Travel Mode (hide vaults at borders) | Not offered | Included with every plan |
| Sharing with people who don't use the app | NordPass users only | Yes, with expiry and history |
| Offline editing | View and copy only | Add, edit, delete, syncs later |
| Attachments | 3GB total, 40MB per file | 1GB per user, 2GB per file |
| Email masking | Built into paid plans | Needs a separate Fastmail account |
| Support | 24/7 live chat, free users included | Email, X, community forum |
| Developer tools | None | CLI, SSH agent, Git commit signing, SDK |
| Watchtower-style alerts | Password Health and Data Breach Scanner (paid) | Watchtower (all plans) |
| Emergency Access | Paid plans | Not the same feature set |
| Passkeys | Create, use, share | Create, use, share |
| Apple Watch app | Not listed | Yes |

A few notes on that table. Email masking is the one most people underestimate: NordPass suggests a mask when you sign up for a new service and includes it on every paid plan, while 1Password's Masked Email needs a Fastmail subscription on top. Attachments go the other way. NordPass gives more total space but caps each file at 40MB, so a 200MB video won't upload, while 1Password accepts single files up to 2GB against a 1GB per-user allowance.

Reviewers who have tested both describe autofill as workable on each, with NordPass occasionally needing a click in the field before the prompt appears and a handful of sites requiring copy-paste. One reviewer needed extra configuration to get NordPass autofill working on Android. Treat those as reported quirks rather than a pattern.

## Family and small-team seats

NordPass Family covers **6 user accounts**, each with an independent encrypted vault, for $44.28 in the first 12 months. 1Password Families covers **5 users plus 5 guests** for $53.88 in year one, and guests don't need their own account, which is how you share a streaming login with a housesitter or a contractor.

A six-person household comes out ahead on NordPass. A five-person household that regularly shares with people outside it gets more usable seats from 1Password despite paying more.

Small teams line up differently again. NordPass Teams is $1.99/user/month on an annual plan but is sold only as a 10-user pack, so a three-person team pays for ten seats. 1Password's Teams Starter Pack is $24.95/month billed annually for up to 10 members and expands to 20.

The enterprise comparison usually gets quoted wrong. If you need Okta or Entra ID single sign-on, NordPass Business at $3.99/user/month doesn't include it; that sits on **Enterprise at $5.99/user/month with a 5-user minimum**. The real matchup is Enterprise against **1Password Business at $8.99/user/month with a 1-user minimum**, which bundles Okta, Entra ID, OneLogin and Duo integrations, role-based vault permissions, provisioning through Okta, Google Workspace, Rippling and JumpCloud, and event streaming to SIEM tools such as Splunk.

## When NordPass is the wrong choice

Skip it if you edit entries on a plane with no connection, since NordPass only lets you view and copy offline while 1Password lets you add, edit and delete. Skip it if you share credentials with clients or family members who won't install anything, because NordPass sharing stays inside its own user base. Skip it if you're a developer who wants an SSH agent, CLI access or Git commit signing, or if you want a watchOS app. Students and frequent border-crossers should also look closely at Travel Mode, which removes any vault you haven't marked safe for travel from your devices and restores it afterwards.

## The decision rules

- One person, one device, no budget → **NordPass Free**.
- One person who wants breach alerts, attachments and several devices → **NordPass Premium, $23.88 for the first 12 months**.
- Six people under one roof → **NordPass Family, $44.28 for the first 12 months**.
- Five family members plus outside collaborators, or a traveller, or a developer → **1Password**, at $2.99/month in year one and $3.99 after.

Before you pay, confirm two numbers on the checkout screen: the renewal price NordPass will charge after the first term, and whether the discount you're looking at is still running. NordPass dates its promotions, and the 2-year plan's three bonus months expired on 9 December 2026, so any 2-year figure you saw during the autumn is no longer the price you'll pay today.

👉 [Check NordPass's current plans, first-year price and renewal cost](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
