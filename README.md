# White Label AI Chatbot for Agencies: CloseBot's Plans, the $0.012-per-Message Math for 5 and 10 Clients, and How Far the White Label Really Goes

CloseBot sells white label on exactly one plan. The Agency plan lists at **$397 a month** and meters usage at a flat **$0.012 per message** that you re-bill at whatever markup you set. The Business plan, the tier most buyers start on, has no white label and no client re-billing at all.

That single split decides whether CloseBot fits your agency, so it's worth settling before you read anything else on the pricing page. What follows covers every plan CloseBot currently sells, what the white label actually includes, what 5 and 10 clients cost per month, and the cases where another platform is the better buy.

> **Most agencies selling to 5+ clients should price out the Agency plan, not Business.** $397/month plus $0.012 per message, re-billed through your own Stripe account. Stay on Business only if you run agents for your own business and never resell them. Skip CloseBot entirely if you need the admin panel and outbound email on your own domain, need to bring your own model key, or work mainly outside HighLevel and HubSpot.
> 👉 [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## Every CloseBot plan on the pricing page

CloseBot runs four tiers. Free and Business are built for businesses running their own agents. Agency is the reseller tier, with a branded client portal and re-billing. Growth is a custom contract that adds HIPAA, quarterly audits, priority uptime and support.

| Plan | Who it's for | Usage and limits | Price and billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | Testing one agent, very low volume | 100 messages a month included, then $0.08 per message; 1 seat; unlimited agents | $0 | [Start free](https://closebot.com/plans?fpr=li87) |
| **Business** | A single business running its own agents | 500-message monthly ceiling you can raise; going over draws from a wallet at a 2x per-message rate; unlimited seats and uploads | $97/month, or $81/month billed yearly ($970 a year) | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies reselling done-for-you agents | Unlimited agents and sources; $0.012 per message, billed to your wallet and re-billed to clients at your markup | $397/month | [Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| **Growth** | Regulated and enterprise clients | HIPAA, quarterly audits, priority uptime and support | Custom quote | [See all plans](https://closebot.com/plans?fpr=li87) |

A few parameters that matter more than they look:

- **White label and re-billing are Agency-only.** CloseBot's own plans page says the Business plan "doesn't give you a view of setting up re-billing, white labeling, and more that the agency plan offers."
- **Messages are metered separately on Agency.** The $397 is the platform fee; usage runs through a wallet at $0.012 per message. Your client tops up their wallet, that payment lands in your Stripe account, and your own wallet pays CloseBot. The gap between the two is your margin.
- **Business plans don't pay per message inside the ceiling.** You buy a higher ceiling to get better bulk pricing; only overflow is charged, at double rate.
- **No bring-your-own-key.** CloseBot states it does not allow BYOK, citing security compliance. If a client insists their traffic run on their own OpenAI key or a local model, this platform is out.
- **7-day trial on the paid plans.** No money-back window is advertised, so use the trial to validate a real client build before you commit to a year.

One caveat worth carrying into checkout: CloseBot's entry-tier price has been listed at more than one figure over the past year, and the Agency number has been quoted unchanged since spring. Confirm the amount on the checkout screen rather than on a comparison post, including this one.

## How far the white label actually goes

"White label" means three different things depending on who's selling it, and the difference shows up the first time a client asks for the login URL.

**Layer one, badge removal.** The chat widget carries your colours and name instead of the vendor's. Almost every platform at this price does this.

**Layer two, a branded client portal.** Your client logs in, sees their conversations, leads and reports, and never sees the vendor's logo. This is what CloseBot's Agency plan provides, along with the re-billing plumbing that lets you charge them through your own Stripe account.

**Layer three, your infrastructure.** The admin panel, the login domain and the notification emails all sit on your brand, usually on a dedicated server. CloseBot's plans page does not promise this. Nothing there mentions a custom domain for the portal or branded sending infrastructure.

If a prospect asks whether the tool will look like your software down to the URL in the address bar, get that answer in writing before you sign the retainer. Layer two is enough for most local-service and clinic clients. It is not enough for a client who wants to believe you built the software.

👉 [Put your first client on the Agency plan and test the portal under your brand](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## What 5 clients and 10 clients cost

The flat fee does not scale with your client list, which is where the economics turn. Here is the Agency plan at a moderate 2,000 messages per client per month, and at a light 500:

| Clients | Messages each | Monthly messages | Usage at $0.012 | Plus platform fee | Total | Per client |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 2,000 | 10,000 | $120 | $397 | **$517** | $103.40 |
| 10 | 2,000 | 20,000 | $240 | $397 | **$637** | $63.70 |
| 10 | 500 | 5,000 | $60 | $397 | **$457** | $45.70 |

Annualised, ten clients at 2,000 messages each runs about $7,644 in platform and usage cost. The number that should drive your pricing decision is the marginal one: once the $397 is covered, client number eleven costs **$24 a month** in messages and nothing else. That is the whole argument for the Agency plan over stacking individual Business subscriptions.

On the revenue side, billing those ten clients $250 a month each produces $2,500 against $637 of cost. CloseBot's own page frames the upside in similar terms, noting that some agencies charge around $100 a month per client while others bill four figures. Your price should follow the value of a booked appointment in that vertical, not the platform's cost.

Run the same arithmetic at your real message volume before you commit. A dental practice with heavy after-hours traffic and a B2B consultancy with forty enquiries a month are not the same business, and a 4,000-message client eats the margin on a $150 retainer.

## What you're actually building, and how long it takes

Each agent qualifies a lead, books appointments, tags the contact, maps custom fields back to the CRM, and triggers follow-up sequences based on what was said in the conversation. Native integrations run to HighLevel and HubSpot, with Stripe handling the agency wallets.

Knowledge storage is billed on text size only, not on files. CloseBot's documentation puts 1MB of text at roughly 1,000 pages, so a normal service-business site plus a price sheet and an FAQ costs almost nothing to index.

There is no official launch-time claim from CloseBot, and you should distrust any you see elsewhere. In practice the clock is set by two things you control: how clean the client's source material is, and whether their CRM custom fields are already mapped. A client with a maintained knowledge base and tidy HighLevel fields goes live quickly. A client whose pricing lives in a PDF from 2023 does not, on any platform.

## When CloseBot is the wrong pick

CloseBot is a specialist tool for CRM-attached lead follow-up. Four situations where the alternatives are stronger, using published prices:

| Your requirement | CloseBot's position | Where else to look |
| --- | --- | --- |
| Admin panel and email on your own domain | Agency plan gives a branded client portal; custom domain not promised on the plans page | A dedicated white-label server arrangement, priced either as a revenue share after hosting costs or from $299/month flat with unlimited client apps |
| Lowest cost per client at small volume | $397 platform fee plus usage, which is heavy at 3 clients | Per-site pricing with reseller tiers: $49 list, dropping to $34.30, $29.40 and $24.50 per site as live site count rises |
| Strict per-agent permissions and clean client separation | Shared agency account, unlimited agents | Workspace-per-client models with isolated bills, though some of those still lack per-agent permissions and custom domains |
| Full control of billing and 0% commission | Re-billing runs through CloseBot's wallet and Stripe setup | Agency packages that charge a flat platform fee and take no cut of what you invoice |

Two more points from the same comparison set. Some platforms hold client attribution in writing, for example keeping a client you registered yours for at least 12 months and redirecting them back to you if they contact the vendor directly. Others bundle custom domain and brand removal into the agency add-on at a fixed monthly price, such as $294/month for 15 chatbots and 11,000 message credits. Ask every vendor, CloseBot included, what happens when a client emails them directly. It is the question that decides whether you're building an asset or renting one.

Compliance is the other line item. HIPAA sits on CloseBot's custom Growth tier, not on Agency. If you serve clinics in the US, price Growth before you quote the retainer.

## The questions that decide the purchase

**Can my client log in without seeing CloseBot?** Yes, on the Agency plan. The client portal is branded and carries your logo. On Business there is no client portal to speak of.

**What happens when a client burns through their messages?** They top up the wallet. On Agency that top-up pays into your Stripe account and your wallet settles with CloseBot at $0.012, so overflow is revenue rather than a surprise invoice. On the Free plan, overflow is $0.08 a message; on Business it draws from your wallet at double the normal per-message rate.

**Do I need the Growth plan?** Only for HIPAA, quarterly audits or contractual uptime commitments. A standard marketing agency selling to local businesses does not.

**Is there a refund if it doesn't work out?** There is a 7-day trial on the paid plans and no advertised money-back window. Build one real client agent during the trial week.

## Pick by client count

- **One business, no reselling:** Business at $97/month, or $81/month on the yearly billing. Agency features would be dead weight.
- **Two to four clients, light traffic:** the Agency plan is defensible but thin. At 500 messages per client you're paying about $150 per client per month all-in.
- **Five to fifteen clients on HighLevel or HubSpot:** Agency at $397 plus $0.012 per message is the straightforward buy, and per-client cost falls every time you add one.
- **Clients in healthcare, or anyone demanding your domain in the URL bar:** price Growth and compare against a dedicated white-label server before you promise anything to the client.

Before you pay, confirm two things: the exact Agency price on the checkout screen, since published figures have moved, and what the client attribution terms say about direct contact. Everything else you can test inside the trial week.

👉 [Compare the Agency and Business plans at current pricing](https://closebot.com/plans?fpr=li87)
