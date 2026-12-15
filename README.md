# ETHConf emails

The automated and scheduled ETHConf emails, as HTML. Every one is a draft. None are live. Nothing is sent or scheduled yet.

Each folder has the HTML, plain text where it exists, and a desktop preview. Merge fields use Handlebars: `{{Field}}`, and `{{{Field}}}` for raw HTML.

## 1. Purchase confirmation (`purchase-confirmation/`)
- **Trigger:** right after a ticket order completes. One email per order to the buyer, not one per attendee.
- **Audience:** everyone who buys a pass. One version each for General, Pro and VIP.
- **Subject:** "Your ETHConf General pass is confirmed" (Pro and VIP swap the pass name). Preheader: "Your <Tier> pass is confirmed for June 14-15 at the Javits Center in New York City."
- **Layout:** order confirmed, your order, your pass includes, "Share that you're going" with a quiet "Create your social banner" button linking to https://ethconf.com/social-banner, referral (friends get 10% off), then help lines. Smaller buttons for the ticket page and calendars.
- **Merge fields:** FirstName (the greeting reads "Hi," when empty), PassType, Quantity, AmountPaid, ORDER_ID, TicketURL, REFERRAL_URL, REFERRAL_CODE, CALENDAR_GOOGLE_URL, CALENDAR_ICS_URL.
- **Status:** draft, not uploaded.
- **Open questions:**
  - Referral reward: your friends get 10% off when they buy with your link. Before going live: update ethconf.com/social-banner and set up referral code generation for the 10% friend discount. Full details in purchase-confirmation/README.md.
  - What does the social-banner page show?
  - Is there a per-order ticket link, or only the one ticket and transfer page?
  - Which reply-to address, and who answers it?
  - Amount paid format, and whether it includes fees or a code.

## 2. Abandoned cart (`abandoned-cart/`)
Three emails per pass type, 9 in all (General, Pro, VIP). `templates/` has the master templates with merge fields. `tier-previews/` has each one filled in for each pass. `screenshots/` has desktop previews.

**Timing and rules**
- Email 1 goes out 1–2 hours after the cart is left.
- Email 2 goes out 48–72 hours after, with an extra 10% off.
- Email 3 goes out 24 hours before a real price deadline. It is tied to the price schedule, not to when the cart was left. If the next phase has no higher price, it doesn't send.
- All three stop the moment someone buys.
- Email 2 is the only discount in the flow and goes out once per person. It skips carts that already have a promo applied and carts with 5 or more passes.
- At least 24 hours between any two cart emails to the same person.
- Prices are read live when the email is sent. None are written into the templates.
- Dev work: auto-applying the 10% code needs dev work. Checkout doesn't take a code in the link today. Until then, the code shows in the email to type in at checkout.

| Email | Trigger | Subject | Main CTA and link |
|---|---|---|---|
| 1. Reminder | 1–2 hours after the cart is left | "Your ETHConf pass is waiting" | "Complete your registration" → `{{CheckoutRecoveryLink}}` |
| 2. Extra 10% off | 48–72 hours after | "An extra 10% off your ETHConf pass" | "Claim your 10% off" → `{{DiscountCheckoutLink}}` (same as the recovery link until auto-apply exists) |
| 3. Price increase note | 24 hours before a real price deadline | "ETHConf prices increase on {{PriceIncreaseDate}}" | "Secure current pricing" → `{{CheckoutRecoveryLink}}` |

- **Audience:** people who started checkout, gave an email, and haven't bought.
- **Merge fields:** PassType, PassLabel, PassColor, PassBenefitsHtml, CurrentPrice, FullPrice, TotalSavings, CheckoutRecoveryLink, UNSUBSCRIBE_URL. Email 2 adds DiscountedPrice, DiscountCode, ExpiryDate, DiscountCheckoutLink. Email 3 adds Date, PriceIncreaseDate, NextTierPrice, SavingsBeforeIncrease, DiscountActive, and the discounted versions of those (NextTierDiscountedPrice, SavingsBeforeIncreaseDiscounted).
- **Status:** draft, not built, not live.
- **Open questions:**
  - Should Email 2 run while the Winter Sale is live? The default is no.
  - Can the checkout link restore the cart and keep the pass they picked?
  - Which timing does Kartik want: 24 hours and 1 week, or the 1–2 hour, 48–72 hour plan above?

## 3. Super Early Bird final notice (`final-notice-dec16/`)
- **Trigger:** scheduled send, Wed Dec 16, 9:17 AM ET.
- **Audience:** the full ETHConf mailing list, with 2027 ticket buyers removed first.
- **Subject:** "48 hours left for Super Early Bird passes to ETHConf". Two other options are in `email-3-48hr-subjects.txt`.
- **Main CTA:** "Get your pass" → https://ethconf.com/tickets (tracked link).
- **Merge fields:** none besides the unsubscribe link.
- **Status:** draft. The final version lives in SendGrid and needs my OK before it's saved there.
- **Open questions:** the date wording in this file needs a check against the SendGrid draft. Super Early Bird ends Fri Dec 18 at 11:59 PM ET, and new prices start Sat Dec 19.

## 4. Winter Sale (`winter-sale/`)
Two emails. Subject options are in `subjects.txt`.
- **Launch, Thu Dec 24:** "ETHConf Winter Sale: 20% off every pass through January 8". Main CTA "Get 20% Off Your Pass", linking to the Winter Sale link.
- **Last call, Thu Jan 7:** "Last call: the ETHConf Winter Sale ends Friday". Main CTA "Get Your Pass", linking to the Winter Sale link.
- **Audience:** the full ETHConf mailing list, with buyers removed.
- **Merge fields:** none besides the unsubscribe link.
- **Status:** drafts, not uploaded. The Jan 5 reminder isn't drafted yet.
- **Open questions:**
  - Show the savings against full price (up to $2,000) or against Early Bird (up to $200)?
  - Start Dec 24 or Dec 28?
