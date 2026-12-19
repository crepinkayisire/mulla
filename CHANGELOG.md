# Changelog

## New card layout

- Home, Savings and Loans cards now follow the new mockup:
  - top left: the account title (Current account, Savings account or Loans account), with the account number and currency under it (e.g. 4410 2286 · RWF);
  - top right: the card's action button (Top up, Set a target or Score 809);
  - bottom left: the balance label with the show/hide toggle, and the amount.
- Numbers and currencies come from the signed-in account; business shows its own number.
- Card size, glass style and everything else are unchanged.

## Pay multiple people

- Send money: "+ Add notes" is replaced by "+ Add another recipient" (personal and business owners; not shown for Pay, Buy, Request or employee logins).
- It opens a new "Pay multiple people" screen. The person you picked is already there with the amount you typed, and the contact picker opens for the next person.
- Add people from your contacts or by typing a full phone number. Each person gets their own amount and can be removed.
- Total includes the usual send fees. Continue needs at least two people, an amount for everyone and enough balance.
- Check and confirm lists each person and amount, then the fee and total. After your PIN, the receipt shows the same breakdown and each payment appears separately in Recent.

## Account number removed from the Home card

- Removed "Ac No." and its copy button from the Current account card; Top up stays bottom left.

## Account number on the Home card

- The Current account card shows "Ac No. 1234 5678" in the bottom right, in line with Top up, with a copy button (a tick shows once copied).
- The number comes from the signed-in account, for both personal and business.

## Home card back to the Savings/Loans style

- Reverted the single balance card: Home again shows the "Current account" card with the same layout as the Savings and Loans cards (title, balance, Top up bottom left).

## Single balance card on Home

- Home now shows one balance card for personal and business accounts; the Savings and Loans cards and the "Current account" title are gone.
- "Available balance" with the show/hide toggle sits top left, the balance is large underneath, and the white Mulla logo is top right.
- Bottom row: "Ac No. 1234 5678" with a copy button (shows a tick once copied) on the left, "+ Top up" on the right.
- The account number comes from the signed-in account (custom accounts use their own number).
- The card keeps its 188px size and glass style. Everything else on Home is unchanged.

## Even spacing inside the account cards

- On every account card, the space between the title and "Available balance" (or "Saved", "You can borrow up to", "Outstanding balance") now matches the space between the amount and the button below it.

## Back to the single account cards, now with titles

- The stacked cards on Home are gone. Home is back to the single current-account card, and the savings and loans cards are back on their own pages.
- Every card has a title at the top: **Current account** on Home, **Savings account** and **Loans account** on their pages, and **Float account** for agents. Group cards keep showing the group's name.
- The cards stay the same size, with Top up, Set a target and the credit score button in the bottom-left corner. The loans card with an active loan has slightly tighter spacing so everything fits.

## Home balance is now a wallet-style stack of account cards

- The balance area on Home (personal and business accounts) is a stack of three overlapping cards, from back to front: **Savings account**, **Loans account**, **Current account**. The current account is in front by default.
- All three cards are the same size, the same blue and the same shape. The cards behind show only their top 44px, with the account name on the left and the balance on the right. There are no gaps, no shrinking widths, no extra colours and no dots.
- **Current account:** Available balance with the show/hide eye, and Top up.
- **Savings account:** Total savings, with Add savings and Withdraw.
- **Loans account:** Outstanding balance, with Repay and View loans.
- Tap a card's visible strip to slide it to the front with a short spring animation (about 360ms). The card that was in front moves directly behind it. The stack always stays the same height.
- If your phone is set to reduce motion, cards switch places without animating.
- Amounts come from your real accounts: current balance, savings, and what you still owe on your loan. The business demo account uses sample amounts (RWF 1,250,000 saved, RWF 750,000 owed).
- Mulla remembers which card you brought to the front for each account. Demo scenarios start again with the current account in front.
- Unchanged: the header, Send / Buy / Save / Loans, Approvals and Recent. The agent account keeps its single float card.

## Same-size cards, Mulla icon in the header, initials back on Your accounts

- The Home card, Savings card and Loans card are now all the same size as the Loans card. Top up, Set a target and the credit score button sit in the bottom-left corner of each card.
- The top of Home shows the Mulla icon next to the account name and username, instead of initials.
- Your accounts (and the Switch menu in My account) shows initials again instead of the person and store icons. If you picked an emoji avatar, your own account shows it.

## Account name and username replace the Mulla logo on Home

- The top of Home now shows your avatar (initials or emoji), the account name with the blue verified badge, and the @username, instead of the Mulla logo.
- Tap it to switch accounts. This works the same on personal, business and agent accounts.
- The cards no longer show the name and username. They show only the balance, Top up and any red pending badge (top right), and are shorter as a result.
- Long-press your name to open the demo panel. It used to be a long-press on the logo.

## Welcome screen on smaller phones

- On smaller phones (like the iPhone SE), the Welcome to Mulla sheet can scroll just enough to reach Get started. On standard phones it still fits and doesn't scroll.

## Usernames, a new colour palette, avatars, verified badge and a new Invite friends page

- **Create account** (Add account and the first account after sign-up):
  - "Alias" is now **Username**. It fills in as you type the account name (Travel fund → `travel.fund`, Aline Ingabire → `aline.ingabire`), and you can still edit it.
  - Under the field it says whether the username is available ("✓ @travel.fund is available") or taken (in red). You can't create the account with a taken username.
  - Currencies are RWF, USD, EUR and GBP only.
  - The explainer text is gone, the colour swatches are centred under the card, and the whole form fits on one screen without scrolling.
- **New colours:** Blue, Indigo, Teal, Coral and Berry. Each account type gets the same colour in a different shade: lighter for personal, deeper for business.
  - The same palette is in My account → Appearance → Home wallpaper. Picking one changes the current account's background and card straight away, and each account keeps its own colour. Your own photo is still an option.
  - Business accounts with no colour chosen use the deep blue.
- **Avatar:** your 2-letter initials show by default. My account → Avatar lets you pick an emoji avatar instead (15 options, with skin tone) or go back to initials. The avatar shows on the Home card next to the account name.
- **Blue verified badge:** shows once your ID is verified and you've topped up at least RWF 5,000 in total. It appears next to your name on the Home card, in My account and in the account switcher.
- **Switch account** (the switch sheet and the My account Switch dropdown): each row shows only the account name and username, with a person icon for personal accounts and a store icon for business and agent accounts.
- **Cards:** Top up (Home), Set a target (Savings) and the credit score pill (Loans) now sit under the amount. The cards are a little taller.
- **New user Home (Welcome to Mulla):** no Send / Buy / Save / Loans buttons, and the sheet stays put instead of scrolling.
- **Gender:** Female or Male only, in sign-up and Personal details.
- **Invite friends** (now just under Security in My account):
  - You get **RWF 500 for each new friend whose ID is verified**. This replaces the RWF 1,000 top-up rule.
  - The invite code and link each have a copy icon next to them.
  - Share invite link is the main button. Invite by phone number is the second button under it.
  - The only link under "Your invite" is "See what your friend sees".
  - "How it works" has three illustrated steps.
  - An invited friend's welcome says "Verify your ID to activate your account". In the prototype a new person's ID check finishes about 12 seconds after sign-up. Then they get "Your account is active" and the inviter gets +RWF 500 and "You earned RWF 500".
- **No more simulated notifications:** no automatic payment request for new users, no push banners, and no "Simulate a notification" menu in the demo panel. The short notification titles and the new-user notifications stay.

## Create account: type toggle on top, colours under the card, lighter business colours

- The Personal / Business toggle is now the first thing on the form, above the card preview.
- The colour swatches sit on the right, just below the card, as a compact row of 5. The "Colour" and "Account type" labels are gone.
- Business colours are lighter and muted instead of near-black: Navy, Slate, Plum, Forest and Teal. White text stays readable.
- This applies to both Add account and the first account after sign-up.

## Mulla invites with a referral bonus; no keyboard until you tap a field

- **Invite friends** (My account → Invite friends · "Earn RWF 1,000"):
  - Shows how much you've earned, your invite code and link (e.g. `ALINE24`, mulla.rw/i/ALINE24), Copy link, Invite by phone number and Share invite link.
  - "How it works" has three steps.
  - "Your invites" lists each friend with their status: Invited, then Joined (waiting for a RWF 1,000 top-up), then Active (+ RWF 1,000 bonus paid). Tap a pending invite to send a reminder.
- **The friend's side:** opening an invite link (`#invite=ALINE24`) shows "Aline Ingabire invited you to Mulla", the invite code, three perks, **Accept invite** and "I already have Mulla".
  - Accepting starts sign-up with the code ("Aline Ingabire invited you with code ALINE24").
  - The new account's welcome says "Top up RWF 1,000 or more to activate your account."
- **Becoming active:** when the friend completes a top-up of RWF 1,000 or more:
  - Their account becomes active, with a "Your account is active" notification.
  - The inviter gets RWF 1,000 in their current account ("Referral bonus · Kevin Mugabo").
  - The inviter also gets "You earned RWF 1,000" and, earlier, "Kevin Mugabo joined Mulla" notifications.
- **Each person keeps their own money:** switching between people (Aline, a new sign-up, etc.) now keeps each one's balance, transactions, loan and notifications separate.
- **Demo panel:** "A friend you invited tops up" (Claudine becomes active) and "Open an invite link".
- The send flow's "Invite to Mulla" link now carries your invite code.
- Values are placeholders in `LENDING_RULES.referral` (bonus RWF 1,000, minimum top-up RWF 1,000).
- **No keyboard pop-up:** no field focuses itself anymore. The keyboard opens only when you tap an input, on amount, phone, code and form screens.

## Multiple accounts again; first account uses the create-account screen

- **Accounts:** the one personal + one business limit is reverted. "+ Add account" opens the create-account form again, and you can add as many accounts as you like. Automatic repayments stay optional.
- **Sign-up:** after you confirm your PIN, the "You're all set" summary is skipped.
  - You go straight to "Create your account", the same screen as Add account: live card preview, name, alias, currency dropdown, account type and colour.
  - Name and alias are prefilled from your details (e.g. Kevin Mugabo, @kevin.mugabo).
- **The new user's home:** it uses the colour, currency, name and alias you chose. It starts empty (RWF 0, balance shown) with the Welcome to Mulla screen and the new-user notifications.

## Optional auto-repayments, one personal and one business account per person

- **Automatic repayments are optional again:**
  - After borrowing, Done goes to the loan page with no forced "Set up repayments" step.
  - The "Set up now" banner is gone.
  - Auto-repay can be turned on or off at any time from the Auto-repay button.
- **Accounts per person:** each identity can have one personal account and one business account.
  - "+ Add account" only offers the type you don't have yet.
  - If you already have both (as Aline does), it opens "Open another account". This explains the rule and has a "Sign up with a new number" button that starts sign-up with a different phone number or email.

## New accounts, account switcher, notifications

- **Add account:**
  - Create account sits at the end of the form instead of floating.
  - Currency is a dropdown (flag, code and name).
  - New Colour picker: 5 pastel gradients for personal accounts (Sky, Lilac, Peach, Mint, Rose) and 5 dark ones for business (Midnight, Graphite, Plum, Forest, Ink blue). The preview card updates as you pick.
- **The new account:** Home uses the chosen gradient and shows the chosen currency (e.g. "USD 0.00"), with the balance visible. Recent and All transactions show the Welcome to Mulla screen.
- **My account:** a "Switch" dropdown in the title lists every account. Picking one switches to it and stays on My account.
- **MoMo/Airtel PIN prompt:** the yellow MTN MoMo header band is removed.
- **Analytics arc:** thinner (10 px) and wider, with more room and a larger font for the Balance figure.
- **Notifications:**
  - Titles are now just the action and the amount, with the details in the subtitle. For example, "Payment request for RWF 6,000" / "From Divine Uwase · Lunch on Friday", and "Spending report · November 2026".
  - Loan reminders and decisions follow the same style ("Payment due: RWF …", "Loan of RWF … approved").
  - New users and new accounts get their own notifications ("Welcome to Mulla", "Borrowing limit: RWF 0") instead of Aline's.
  - **Simulated notifications:** a push banner slides in at the top. A new user gets "Payment request for RWF 25,000" a few seconds after landing. The demo panel has "Simulate a notification" (money received, which also credits the account; payment request; spending report). Tapping the banner opens Notifications.
- The New user scenario now shows the balance (RWF 0). Scenarios clear simulated notifications.

## Excellent credit score is green

- The Excellent band is now green everywhere: the arc's last segment and marker, the score label, the tier card's dot and ticks, and "Excellent" factor ratings.

## What each credit score gets you

- The Credit score page has a new "What each score gets you" section, right under the arc. It shows the four bands:
  - Poor (300–579)
  - Fair (580–669)
  - Good (670–739)
  - Excellent (740–850)
- Each band lists what it unlocks: borrowing limit, products, interest discount and decision speed. Your band is highlighted with "You're here".
- If you aren't at the top band, a note says how many points you need for the next one and what it unlocks.
- Users without a score see the same list.
- The values live in `LENDING_RULES.scoreTiers` and are placeholders for Risk to confirm.

## Idle timeout goes straight to the PIN screen

- After the idle timeout, the app opens the "Hi, Aline · Enter your 5-digit PIN" screen directly. The "You've been signed out" page is no longer shown.
- The timeout now also applies while a flow screen is open. Forgot PIN is the exception.

## Request link, required auto-repayments, score arc, Mulla USSD sheet

- **Welcome (new user):** the orbit lines around the Mulla icon are removed. The sparkles stay.
- **Send and Request toggle:** the Send/Request tabs are removed.
  - Send money has a blue "Request" link in the top-right of the header.
  - Request money has a "Send" link in the same place.
  - This applies to the recipient picker and both forms.
- **Recently called (new user):** 5 of the 9 numbers now show a saved phonebook name (Mama, Patrick Habineza, Uncle Jean, Claire Uwimana, Landlord - Habimana). Their row shows the number and when they were called.
- **Automatic repayments are required:**
  - After a loan is paid out, Done opens "Set up repayments", pre-filled with the instalment amount. It has no skip and no turn-off.
  - While a loan is active, automatic repayments can be changed but not turned off.
  - If a borrower has a loan without automatic repayments, the Loans page shows a "Set up now" banner.
- **Credit score:** the bar is now a semicircle arc in four colour bands (Poor, Fair, Good, Excellent) with a marker. The score and band sit inside the arc.
- **Offline sheet:** the title is now "Use Mulla USSD". A short line explains that the payment goes through USSD because you're offline. Below it is the "Dial *505*…#" button.

## Credit score, loans info, farmer loan, USSD *505#, new-user contacts

- **Welcome (new user):** the welcome now sits straight on the white sheet, with no card. The illustration no longer catches touches. This should fix the swipe-to-scroll problem on iPhone, which couldn't be reproduced here.
- **New user's All contacts:** "My contacts" (phonebook) comes first, followed by 9 recently called numbers. Tapping a number starts a send to it.
- **Automatic savings:** the Quarterly option is removed.
- **USSD:** the short code is now `*505#` (`LENDING_RULES.ussdCode`). The "Sent by USSD" sheet has one primary button, e.g. "Dial *505*1*0739916604*5000#".
- **Icons:** received money shows a blue plus. Anything loan-related (disbursement, repayment, group loan) shows the Loans icon.
- **Loans ⓘ:** opens "How loans work". It lists each product with its amounts, terms and rate, plus costs, grace period, late fees and early repayment.
- **How savings work:** Interest 10% p.a., Withdrawals Instant, Withdrawal fee Free, Target (editable) and Auto-savings (Active/Inactive, tap to change).
- **Loan products:** each has an emoji. Overdraft is renamed Personal loan. There is a new 🌾 Farmer Loan, with placeholder terms: RWF 50,000–1,000,000, 3/6/12 months, 2% a month.
- **Credit score:**
  - A pill on the Loans card shows the score and band, e.g. "Credit score 809 · Excellent".
  - Tapping it opens the details: score, a 300–850 bar, five factors and tips.
  - It's worked out from the demo data by `creditScore()`, a placeholder model.

## Offline USSD, RWF 20 send fee, new icons, savings info, welcome card

- **Proof of loan use removed:** no upload step or banners, and no mention of it in loan terms or loan details.
- **Offline = USSD:** sending, paying, saving and repaying stay available when offline.
  - Each payment is recorded as "Sent by USSD" (pending), and a sheet shows the USSD string, e.g. `*909*1*0739916604*5000#`, with "Open phone dialer".
  - Home shows "Offline · using USSD" with "Check balance by USSD".
  - The short code is `LENDING_RULES.ussdCode`, currently a placeholder `*909#`.
- **Send fee:** a flat RWF 20 to send anywhere (Mulla, eKash, MoMo, Airtel, bank). It is shown on the form, confirm, receipt and payment details. Wording that said sends were free was updated.
- **Not enough money:** the "Move from Savings" option is gone. Top up and Use overdraft remain.
- **Loans and savings never hide amounts.** The eye only hides the current-account balance.
- **Transaction icons:**
  - sent: paper plane (red);
  - received: landing paper plane (blue);
  - purchases: shopping bag;
  - savings: savings purse;
  - loans: unchanged.
- **Savings page:** the "Your savings" and "How it works" sections are removed. An ⓘ button in the top-right opens a "How savings work" page.
- **Welcome card:** before the first transaction, Home shows the "Welcome to Mulla" card in place of Recent. "Get started" opens Top up. It replaces the earlier welcome banner and empty-state text.

## Savings target, category search, list fonts, payment details

- **Your accounts (switcher):** the tick next to the current account is gone. The highlighted border, alias and red badges stay.
- **Savings card:** a "Target" button in the top-left opens the goal editor ("Set a target" when there is none). A progress bar sits under the amount, with "X% · RWF … to go" below it. The separate "Your goal" block further down the page was removed.
- **Choose a category (Send and Request):** the field is now typeable. It filters categories by name and by keyword (typing "taxi" shows Transport). When nothing matches exactly, it offers `Add "…"` with a guessed emoji (school 🎓, rent 🏠, taxi 🚕, tax 🧾 and so on; 🏷️ if there's no match). Enter picks or adds; Escape closes.
- **Analytics arc:** "Left over" / "More out than in" now reads "Balance".
- **Lists:** titles are 16px/500 and amounts 14px/600 everywhere, matching Home → Recent. This covers the agent lists, the analytics category list, the loan history, menus and the account switcher.
- **Payment details and shared receipt:**
  - Own accounts show as owner name + last 4 digits (e.g. `Aline Ingabire •••• 2286`). Contacts get the last 4 digits of their number.
  - The Type row is removed, and Date is renamed Timestamp.
  - Status pill: "Transfer completed" (green), "Transfer failed" (red), "Pending authorization" (orange). It is the same on the shared receipt page and the receipt image.

## Lending, KYC, send and safety (personal profile)

Scope: Aline Ingabire's personal account. Business and Agent were not changed beyond checking that they still load and switch.

All business numbers now live in one object, `LENDING_RULES`, defined just above `INIT` in `index.html`. Each value is marked `// PLACEHOLDER – confirm with Compliance`. The loan maths (schedule, effective annual rate, late fees, early settlement, payment split, reminders) are small functions next to it: `lnSchedule`, `lnStatus`, `lnAllocate`, `lnMake`, `lnReminders` and `feeFor`.

### Demo scenarios
- To open the panel, long-press the Mulla logo on Home or go to `#demo`.
- Scenarios:
  - Loans: new user, active loan, overdue (in grace), late (after grace), defaulted, loan declined, loan under review, partly approved.
  - KYC: KYC expired, KYC expiring soon, KYC valid.
  - Money and network: low balance, offline, slow network (time-outs), MoMo payment fails, pending and failed payments.
  - Session timeout.
  - Reset everything.
- While a loan is under review, the panel also offers **Approve** or **Decline**. A review also decides itself after 20 seconds and sends a notification.
- Codes: any 6 digits work. `000000` gives the wrong-code state and `111111` gives the expired-code state.

### 1. Credit decision and limits
- Loans home shows "You can borrow up to RWF X" from the user's own limit (`s.limit`). It respects the hide-balance toggle.
- The amount is checked against the lowest of three caps: the product maximum, the user's limit, and the eligibility cap (salary). The error names the cap that applies: limit, product, salary, or minimum.
- A "How is my limit worked out?" sheet is available from Borrow and from Loans home.
- The notification "Loan repayment reminder" is now **"Your borrowing limit"**. It reads the same limit value.
- Repayment reminders appear only when something is due: 3 days before, on the due day, overdue, late, or defaulted.
- After the code, there is a decision step:
  - **Approved**: the existing success screen.
  - **Under review**: Borrow is disabled with a reason, and a notification arrives when it's decided.
  - **Declined**: shows the reason category, next steps, a retry date and a smaller-amount offer, with no blame.
  - **Partly approved**: "We can lend RWF X", with Accept or Go back.

### 2. Product eligibility
- Working Capital is locked on a personal account and shows "Available on a business account", with **Switch account** and **Add a business** links.
- Youth & Women: available if the user is aged 18–35 or female, read from Personal details.
- Salary Advance:
  - needs a salary paid in within the last 45 days;
  - is capped at 50% of the last salary (RWF 180,000 gives RWF 90,000);
  - is due on the next payday.
- Overdraft says which account it covers (current account 4410 2286).
- Locked products are greyed out with a reason for that product. None are hidden.

### 3. KYC
- There are three states: valid, expiring soon (within 30 days) and expired.
- What each state allows comes from `LENDING_RULES.kyc.restrictions`. With an expired ID you can receive money and repay, but you can't borrow, and sends are capped.
- An inline banner with **Renew KYC** opens the KYC flow and brings the user back to where they were.
- The KYC screen shows, in order: status, expiry, what you can do, then the choice of document.
- Home shows a banner when the ID is expired or expires within 30 days.
- Aline's default is now a valid ID (expiry 14 Mar 2031). Use the demo panel for the other states.

### 4. Cost disclosure and terms
- Review shows:
  - flat monthly rate;
  - total interest;
  - fees (shown even when zero);
  - total to repay;
  - effective annual rate (monthly IRR × 12);
  - payments, with the last one adjusted for rounding (for example 5 × 36,333 + 1 × 36,335).
- **See full schedule** opens a table with date, amount, principal, interest and balance after.
- The lender is "Mulla Financial Services Ltd" everywhere.
- The terms state the late fee (1% a week), its cap (10%) and the grace period (3 days).
- Proof of use for loans of RWF 200,000 or more:
  - a note on the review screen;
  - an **Upload proof of use** task on the active loan (mocked).
- **Download agreement** opens a printable HTML page.
- The terms, code consent and key errors come from the `LOAN_STR` English and Kinyarwanda tables. Every Kinyarwanda string has a `TODO: professional translation` marker.

### 5. Code confirmation (OTP)
- **Send again** becomes available after a 30-second countdown.
- A wrong code shows how many tries are left. After 3 wrong codes, the code step locks for 15 minutes and shows a link to call 4040.
- The expired-code state has a **Send a new code** button.
- An **I no longer have this number** sheet points to a Mulla agent or a call to 4040.
- On review, you choose where the loan is paid: current account (default) or savings account.

### 6. Active loan and repayment
- Loans home shows:
  - outstanding balance and how much is repaid;
  - the next payment date and amount;
  - links to **View schedule**, **Loan details** and **Download agreement**.
- Borrow is disabled with a visible reason (`maxActiveLoans`).
- Early settlement is the principal left, plus interest for the months that have started, plus fees. The screen shows "You save RWF X".
- The minimum repayment is RWF 500, or the balance if it's lower.
- Before you confirm, a breakdown shows where the payment goes: late fees, then interest, then principal.
- Ways to pay:
  - **Mulla current and savings accounts** (current is the default);
  - **MTN MoMo** and **Airtel Money**, with a push prompt (pending, then received, failed or still waiting);
  - **Pay at an agent**, with the loan account number and a reference.
- Repaying from savings shows the savings balance and warns if the payment takes you below your savings goal.
- Auto-repay settings:
  - source and how often;
  - day of the month;
  - on or off;
  - an explanation of retries.

### 7. Late and default
- Reminders arrive 3 days before the due date and on the due day.
- **Overdue, within the grace period**: an amber banner on Home and Loans.
- **After the grace period**: a Late payment screen with:
  - the late fee, itemised;
  - days overdue;
  - the effect on your limit;
  - **Pay now** and **Talk to us**.
- **Ask for a new payment plan** goes through three steps: reason, plan (+1 to +3 months), then a request pending review.
- **Defaulted**: a collections screen that is firm but kind. It shows:
  - the amount to settle;
  - that the loan is reported to the CRB;
  - three ways to resolve it.

### 8. Send money
- When a typed number isn't on Mulla:
  - the network is detected from the prefix (078/079 MTN, 072/073 Airtel);
  - the user can **Send to MTN MoMo or Airtel Money**, with the fee shown, or **Invite to Mulla**;
  - the "tap Next" text is removed.
- **Not enough money** offers three actions: **Top up**, **Move from Savings** and **Use overdraft**.
- Fees come from `LENDING_RULES.sendFees` for each destination: Mulla free, MoMo/Airtel 1% (minimum RWF 100), bank RWF 500. The fee and total show on the form, the confirm screen and the receipt.
- Per-payment and daily limits follow the KYC tier. When you're close to the daily limit, the remaining amount shows.
- A warning appears if the same amount went to the same person within 24 hours.
- Paying a request keeps its context: who asked, how much and what for. It adds **Decline** and **Remind me later**, and the amount field is labelled "Requested amount".

### 9. Transactions, support and safety
- Transaction details:
  - **Report a problem** opens a form and creates a ticket with a reference and status;
  - sends have a **Send again** option.
- Pending and Failed payments explain what happens next. Failed payments have **Try again**.
- Help and support adds:
  - **I lost my phone** (freeze or unfreeze your account, confirmed with your PIN);
  - **Report fraud**;
  - **My tickets**.
- Sign-in security:
  - after 3 wrong PINs, sign-in locks for 5 minutes;
  - a session-timeout screen appears after 5 minutes without activity;
  - **Forgot PIN** checks your ID number and date of birth, then a code, then sets a new PIN.

### 10. Savings and groups
- The Savings page lists personal savings, Abaturanyi Savings and Umuryango Family Fund. Each group links to its existing group view.
- It shows the interest ("No interest"), the withdrawal rules and an optional savings goal with progress. Set the goal with **Set a savings goal**.

### 11. Global
- **Offline**: a banner shows. Every money-moving entry point (send, pay, buy, top up, save, withdraw, borrow, repay) opens an explanation sheet instead. The browser's own offline/online events also switch this on and off.
- **Slow network**: a send shows "Still waiting… we'll notify you" and a Pending transaction.
- **New user**:
  - "No transactions yet";
  - "Make a few payments to unlock your first loan";
  - no contacts, with a hint to type a number or an @alias.
- Disabled buttons have a visible reason nearby: Borrow, Continue, and the Send limits.

## Values that need a decision (all in `LENDING_RULES`)

| Rule | Current value |
| --- | --- |
| Lender name / regulator | Mulla Financial Services Ltd / National Bank of Rwanda |
| Support phone / email | 4040 / support@mulla.rw |
| Default credit limit / new-user limit | RWF 150,000 / RWF 0 |
| Minimum loan | RWF 5,000 |
| Max active loans | 1 |
| Loan fee | RWF 0 |
| Grace period | 3 days |
| Late fee | 1% of overdue amount per week, capped at 10% of the overdue payment |
| Limit cut while late | 50% |
| Default (collections) after | 90 days overdue |
| Reminder | 3 days before due |
| Proof of use | Loans of RWF 200,000 or more, within 30 days |
| Minimum repayment | RWF 500 |
| Early settlement method | Pro-rata: interest only for months started |
| Review time / retry after decline | "within 2 working hours" / 30 days |
| Auto-repay retries | 2 retries, every 24 hours, partial collection allowed |
| Working Capital | max RWF 500,000, 2.5%/month, 3/6/12 months, business accounts only |
| Youth & Women | max RWF 300,000, 1.5%/month, 3/6 months, female or aged 18–35 |
| Overdraft | max RWF 150,000, 3%/month, 30 days, covers current account |
| Salary Advance | 50% of last salary, 2.5%/month, repaid next payday, salary seen in last 45 days |
| KYC "expiring soon" window | 30 days |
| KYC restrictions | expired: receive yes, repay yes, borrow no, send tier "limited" |
| Send tiers | full: RWF 1,000,000 per payment, RWF 2,000,000 a day; limited: RWF 20,000 / RWF 20,000 |
| "Close to limit" note | at 80% of the daily limit |
| Send fees | Mulla free; MoMo/Airtel 1% (min RWF 100); bank RWF 500 flat |
| Duplicate check window | 24 hours |
| OTP | 6 digits, resend after 30 s, 3 attempts, 15 min lock, 5 min expiry |
| PIN / session | 3 attempts, 5 min lock, 5 min idle timeout |
| Savings | 0% interest; withdraw any time to current account, free |
| MoMo approval wait | 12 seconds |
| Restructure options | +1, +2 or +3 months |
| Partial-approval offer / decline smaller offer | 60% / 50% of the amount asked for (in the decision code) |

## Not finished, or mocked
- **Kinyarwanda**: every string in `LOAN_STR.rw` needs a professional translation. Only the loan terms, code consent and key loan errors are translated. The rest of the app is still English when Kinyarwanda is chosen.
- **Mocked steps**: proof-of-use upload, Add a business, invites, the ticket replies and the Forgot PIN reset. The sign-in PIN stays 12345.
- **Decisions**: credit decisions come from the demo panel, not from a scoring model. The decline reason is a fixed example ("Recent income").
- **Limit cut**: a late payment explains the 50% limit cut, but doesn't change the stored limit.
- **Overdraft**: works like a short loan. It is not an automatic cover on the current account balance.
- **Session timeout**: runs on a real 5-minute idle timer. Reloading the page resets it.
- **Send limits**: the daily total counts today's sends in the activity list only.
