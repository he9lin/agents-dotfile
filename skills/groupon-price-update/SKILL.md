---
name: "groupon-price-update"
description: "Check, change or publish Groupon prices for a client in Groupon Merchant Center: allowed min and max, few-click editing of each option, and never lowering a price unless told to."
---

# Groupon price update

Use this when the user wants to test, change, publish or report Groupon prices for a client's campaign. Learned on the 88 Wellness Spa account on 2026-12-23. If a page looks different, trust the page and tell the user what changed.

## Ground rules

- **Never lower a price unless the user explicitly says to lower that option.** Compare every new price with the option's current live price before entering it. "Set it to the highest allowed" is not permission for a drop: if the highest allowed is below the live price, leave that option untouched and tell the user.
- **Never click Publish unless the user says to publish in the current conversation.** Default to testing prices and reporting.
- Never type, store or repeat a password. If a sign-in is needed, use the browser's sign-in card or ask the user to sign in.
- Before doing anything, check that the business name at the top of the Merchant Center page is the right client. The browser may be signed in to a different one.
- Do not change regular prices, titles, photos or descriptions unless asked.

## The flow

Do this for each campaign:

1. Open the campaign's editor (Edit Campaign).
2. Read every option's regular price and live price.
3. Edit each option that should change, and save it with **Done**.
4. After all options are saved, click **Publish**, check the list, then **Submit for Review**.

## Fast path

1. **Use the browser extension (the `mcp__claude-in-chrome__` tools), not the desktop app's built-in browser.** Edit Campaign opens a pop-up window, and the built-in browser blocks pop-ups that come from Claude's clicks.
2. **Confirm the account** at https://merchant.groupon.com/campaigns. Read the business name in the header.
3. **Open the editor directly by address** in a new tab if the campaign is listed under Known campaigns:
   `https://www.groupon.com/merchant/center/deals/DEAL_ID/edit`
   If it isn't listed: on the Campaigns page, click the "..." button (named "Campaign actions") on the campaign's row, then "Edit Campaign". The editor opens in a new tab, and its address contains the deal ID. Call `tabs_context_mcp` before acting on that tab.
4. **Read the whole editor page once** with `get_page_text`. It lists every option's title, regular price, discount and current Groupon price.
5. **Work out the limits before clicking anything** (see Price rules). Mark each option: allowed, too high, or would be a price drop.
6. **Enter the prices** as described below, batching the steps for one campaign with `browser_batch`. A batch can act on only one tab.
7. **Report** in the table format below.

## Price rules

Groupon requires a discount of 30% to 90% off the regular price.

- Highest allowed = regular price x 0.70, rounded down to the cent. The exact limit is accepted (89.60 passed on a 128.00 regular price).
- Lowest allowed = regular price x 0.10, rounded up to the cent.
- Regular price needed for a rejected price = requested price / 0.70, rounded up to the cent.
- Groupon stores the discount as a percentage with two decimals, so the saved price can move by a cent: 127.99 saved as 127.98, 99.90 saved as 99.89, and 118.44 saved as 118.45. Report the saved price.
- To predict the saved price: round the discount to two decimals, then take regular price x (1 - discount). Prices can only move in steps of regular price x 0.0001, so above a $100 regular price some exact cents can't be reached. Example: on $198.00, 34.85% saves as $129.00 and 34.86% as $128.98, so $128.99 isn't possible. Tell the user the nearest price above and below.
- If the page gives a limit that doesn't match this math, the rule has changed. Use the page's number and tell the user.

Error messages look like "Groupon price should be less than 89.6" and "Groupon price should be more than 9.5".

## Two editors

Groupon has two campaign editors, and the account decides which one opens from Edit Campaign.

- **Old editor:** opens in a new tab at `www.groupon.com/merchant/center/deals/DEAL_ID/edit`. Each option has its own page. Use the two sections after this one.
- **New editor:** opens in the same tab at `merchant.groupon.com/campaign-editor/DEAL_ID/editor`. All options are on one page. Use the section below.

### New editor

**Before entering prices,** check the two things that block publishing, and ask the user for whatever is missing:
- **Photos:** at least 3 are required. The editor shows "At least 3 images must be present" after Continue. Photos can come from the client (PNG, JPG or WEBP, at least 700 x 420 px, no text or watermarks) or from Groupon's free Stock images tab under **Add more**. Add photos only with the user's OK. The picker can reopen on the Stock images tab, so take a screenshot before clicking in it.
- **License:** a massage campaign may need the therapist's license uploaded, showing name and license number. The user can upload it on the "Documents & Compliance" page. It should then show "Verified".

**Entering prices:**
1. Click **Edit** on the option. The form opens in place.
2. Use `find` for the "Enter the groupon price" box and the "Confirm changes" button. Triple-click the box, type the price and press Tab.
3. Click **Confirm changes** once. **Pause appears in the same spot afterward**, so never double-click.
4. The option's price and discount badge update. Repeat for the other options.
5. Leave **Regular Price** alone. It can be edited here, unlike in the old editor.

**Submitting:**
1. Click **Continue** to reach the customer preview. Close the "Customer Preview" notice with Got it and check the prices.
2. Click **Continue** to reach "Documents & Compliance". Upload anything it asks for.
3. Click **Continue** to open the "Submit Changes?" window. It lists every changed option and the photos, and asks for the same agreement as the old editor (see Publishing). Check each price, and get the user's clear yes.
4. Click **Submit for Review**. Groupon returns to the Campaigns page, where the campaign shows "Changes under review".

**Keep the tab open until it's submitted.** The page says progress is saved automatically, but a fresh tab still showed the old prices. If the tab closes, enter everything again.

## Editing an option's price (old editor)

1. On the Campaign Editor page, click **Edit** beside the option. `find` or `read_page` with filter `interactive` lists the Edit buttons in page order: Photos first, then Option 1, Option 2 and so on.
2. On the Options page, check the option name. Then triple-click **Groupon price ($)**, type the price, press Tab and wait a second.
3. Read the result:
   - No red message: the price is allowed.
   - Red message: the price is rejected, and the message gives the limit.
4. Leave the page:
   - To save an allowed price, click **Done**. This only holds it in the open editor tab. It is not live.
   - To discard, click **Cancel**. If a "Cancel Changes?" box appears, click the green **Cancel Changes** button. "Keep Changes" goes back to the form.
5. Confirm that the editor page shows the expected price, then go to the next option.

Screen positions change with window size, so take them from a fresh screenshot or use element refs.

## Publishing

Only when the user has said to publish in the current conversation.

1. Read the editor page once and check each price against the approved list. Check again that no price is lower than the live one unless the user asked for that.
2. Click **Publish**. This does not submit yet. It opens a "Submit Changes?" window that lists only the options being changed.
3. Check that the list holds exactly the approved options and prices. If it lists an option that should stay as it is, click **Continue Editing** and start again in a fresh tab.
4. The window asks for an agreement: that the person is an authorized representative of the merchant and that the merchant consents, under Groupon's Merchant Terms and Conditions. It also says the changes may lead to a contract amendment, emailed within 1 business day. Show this to the user with a table of old and new prices, and get a clear yes for this client before continuing.
5. Click **Submit for Review**. A green banner says the changes were submitted, and each changed option shows "Pending Review".
6. Tell the user the prices are **not live yet**. They go live once Groupon approves them. The campaign can't be edited until then, but the editor offers a **Cancel Changes** link at the top while the review is pending.
7. Close the editor tabs. A tab that still holds unsubmitted prices asks for confirmation and may not close. If so, tell the user to close it and not to submit from it.

## Traps

- **To leave an option exactly as it is, never open its editor.** An option already priced above the limit resets to 30% off as soon as its editor opens, and clicking Done would lower its price. If it was already changed in a tab, open the campaign in a new tab and enter only the other options.
- **Done and Publish sit in the same spot** on their two pages, and so do Cancel and Exit. Click once, wait for the page to change, and look before clicking there again.
- **Done can be green while a red error is showing.** Never click Done with an error on the page.
- **Regular Price and Option Name are locked in the old editor.** Groupon's page says a name change means pausing the option and creating a new one. Groupon also says the regular price must match what the business really charges.
- Prices held with Done exist only in that tab. Don't reload or close it if the user plans to publish. For a clean retest, open a new tab.
- The campaign title may state an old discount (such as "Up To 38% Off") after prices go up. Mention it to the user.
- If Groupon shows fees, or terms that differ from the ones under Publishing, stop and show them to the user first.

## Report format

When testing prices, one row per option:

| Option | Regular price | Live price | Requested price | Result | Lowest allowed | Highest allowed |
|---|---|---|---|---|---|---|

After publishing, one row per option:

| Campaign | Option | Old price | New price | Status |
|---|---|---|---|---|

Also say:
- Whether anything was submitted, and which tabs were left open with prices entered.
- Any saved price that differs by a cent.
- Any option left alone because the change would have been a price drop.
- Any title that doesn't match the service described.

### Chinese version for clients

When asked for a client version in Chinese, keep service names in English and put headers and results in Chinese:

| 服务项目 | 原价 | 希望设置的 Groupon 价格 | 结果 | 最高可设价格 |
|---|---|---|---|---|

Results: ✅ 可以设置 / ❌ 价格过高，无法设置. For a one-cent change, add （系统显示为 $X）.

Note to go under the table: Groupon 要求折扣至少为原价的 30%，所以 Groupon 价格最高只能设为原价的 70%。

## Known campaigns

Prices are from 2026-12-23. Always re-read them on the page.

### 88 Wellness Spa (Brick Township, NJ)

**Massages for 1 or 2**, deal ID `9be9bdb8-b090-4945-96d5-fb35b8ecee94`

| Editor position | Service | Regular price | Price submitted 2026-12-23 |
|---|---|---|---|
| Option 1 | 60-min massage | $95.00 | $63.99 |
| Option 2 | 90-min massage | $128.00 | $89.60 |
| Option 3 | 60-min couples | $190.00 | $127.98 |
| Option 4 | 90-min couples | $256.00 | $179.20 |

**VIP Spa Packages (facials)**, deal ID `9e9bb05b-00fc-405e-9d35-1ae9f7af0f60`

| Editor position | Service | Regular price | Price submitted 2026-12-23 |
|---|---|---|---|
| Option 1 | 60-min facial | $89.23 | $62.46 |
| Option 2 | 90-min package: 60-min facial + 30-min massage (its title wrongly says 60 Min Massage) | $147.88 | $99.89 |
| Option 3 | 120-min package: 60-min facial + 60-min massage | $169.21 | Not changed, live at $119.99 |

The 120-minute package is priced above its $118.44 limit. The user chose to keep it at $119.99, so don't open its editor unless asked.

### Relaxo Massage And Recovery (Green Brook Township, NJ)

New editor. **Massage for 1 or 2**, deal ID `3c3c216d-43f8-4216-8d73-a23e137a6c7d`

| Editor position | Service | Regular price | Price submitted 2026-12-23 |
|---|---|---|---|
| Option 1 | 60-min single, Mon-Thu, hot towels only | $79.00 | $48.99 |
| Option 2 | 60-min single, any day, essential oil and hot stones | $104.00 | $58.99 |
| Option 3 | 90-min single | $136.00 | $88.99 |
| Option 4 | 60-min couples | $208.00 | $117.98 |
| Option 5 | 90-min couples | $272.00 | $177.98 |

Submitted with three stock photos. The therapist license was uploaded and showed "Verified".

### VitalFlow Wellness (849 West Bay Avenue)

Old editor. **Massage of Choice for 1 or 2**, deal ID `62477d83-bc7b-4310-8d59-c6a29ef5edc3`

| Editor position | Service | Regular price | Price submitted 2026-12-23 |
|---|---|---|---|
| Option 1 | 60-min single | $99.00 | $63.99 |
| Option 2 | 90-min single | $144.00 | $93.99 |
| Option 3 | 60-min couples | $198.00 | $129.00 (asked for $128.99) |
| Option 4 | 90-min couples | $288.00 | $198.00 (asked for $197.99) |

When you work on a new client, offer to add its deal IDs here.