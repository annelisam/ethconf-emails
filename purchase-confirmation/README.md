# ETHConf purchase confirmation email

Draft only. Nothing here has been sent, scheduled, uploaded to SendGrid or pushed live.

## What it is and when it fires
A transactional email sent to the buyer right after an ETHConf pass order is paid. One email per order, to the person who bought, not one per attendee. There is one version for each pass type (General, Pro, VIP). There is no unsubscribe link and no sales push.

Subjects (static, no merge tags):
- General: Your ETHConf General pass is confirmed
- Pro: Your ETHConf Pro pass is confirmed
- VIP: Your ETHConf VIP pass is confirmed

Preheader: Your <General/Pro/VIP> pass is confirmed for June 14-15 at the Javits Center in New York City.

## Sections, top to bottom
1. Banner and "You're going to ETHConf" with a short intro.
2. Your order: pass type, quantity, amount paid, order number, dates, venue. Quiet buttons for View your ticket, Google Calendar and Apple / Outlook.
3. Your pass includes: the same four points as the last ticket newsletter, word for word.
4. Share that you're going: "Make your ETHConf banner and share on X that you're going." with a quiet "Create your social banner" button linking to https://ethconf.com/social-banner. There is no big yellow CTA.
5. Your referral link and code, with the reward line: "Your friends get 10% off when they buy with your link."
6. Transfer and help lines, then the footer.

## Files
- ethconf-confirmation-general.html, ethconf-confirmation-pro.html, ethconf-confirmation-vip.html (the emails, merge fields in double braces)
- screenshots/: preview-<pass>-desktop.png and preview-<pass>-mobile.png for each pass (sample data: Alex, order EC-48213)

## Merge fields
| Field | What it is | Example |
|---|---|---|
| {{FirstName}} | Buyer's first name. The greeting is "Hi," when it is empty. | Alex |
| {{PassType}} | General, Pro or VIP | Pro |
| {{Quantity}} | Number of passes in the order | 1 |
| {{AmountPaid}} | Amount paid, formatted | $299.00 |
| {{ORDER_ID}} | Order number | EC-48213 |
| {{TicketURL}} | Link to the ticket or QR page. Also used for the transfer line. | |
| {{REFERRAL_URL}} | The buyer's referral link | https://ethconf.com/r/ALEX4F2K |
| {{REFERRAL_CODE}} | The buyer's referral code, letters and digits only | ALEX4F2K |
| {{CALENDAR_GOOGLE_URL}} | Google Calendar add-event link (all day, June 14-15) | |
| {{CALENDAR_ICS_URL}} | Hosted .ics file | |

Output every URL field unescaped. The greeting uses {{#if FirstName}}, so adjust it if the sending tool uses other syntax. The subject and preheader have no merge fields on purpose.

## The share button
"Create your social banner" links to https://ethconf.com/social-banner.

## The referral reward
The reward is 10% off for the friend who buys with the referral link. The buyer does not get money back. The email says only that, and no other mechanics.

## Before this goes live
- ethconf.com/social-banner needs to be updated. It is the page the share button opens.
- Referral code generation for the 10% reward needs to be configured, so every buyer gets a code and link, and the 10% is tracked.
- Reply-to address: which address "Reply to this email" goes to, and who answers it.
- Per-order ticket link: is there one for {{TicketURL}}? It is used for the ticket or QR page and for transfers.
- Amount paid format: for example $299.00, and if it includes fees or a discount code.
- Calendar times: the calendar event is all day June 14-15 until program times are set.
- Group orders: confirm it is one email per order to the buyer.
- The screenshot prices are sample data.
