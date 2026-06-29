# Google-Ads-Empty-account-detective
Google Ads script that detects dead campaigns, empty ad groups, disapproved ads, and keywords with zero impressions. Sends an HTML report via email.


# Google Ads Empty Account Detective

**File:** `empty-account-detective.js`

This script scans your Google Ads account and detects:

- **Dead Campaigns** — campaigns with no active ad groups
- **Empty Ad Groups** — ad groups with no ads or no keywords
- **Disapproved Ads** — ads with DISAPPROVED status that cannot run
- **Zero-Impression Keywords** — keywords with 0 impressions in the last 30 days

Sends a detailed HTML email report with all findings.

---

## Installation

1. Go to **Google Ads** → **Tools & Settings** → **Bulk actions** → **Scripts**
2. Click the **+** button to create a new script
3. Name it (e.g., "Empty Account Detective")
4. Copy and paste the entire code from `empty-account-detective.js`
5. Update the recipient email in the script if needed:
   ```javascript
   var RECIPIENT = 'your-email@example.com';
Click Authorize to grant permissions

Run in Preview mode first, then schedule daily

What it does
1. Dead Campaigns
Campaigns that are enabled or paused but have zero active ad groups. These campaigns are wasting budget or should be cleaned up.

2. Empty Ad Groups
Ad groups that are enabled but have no active ads OR no active keywords. These groups cannot deliver impressions.

3. Disapproved Ads
Ads with status DISAPPROVED. They won't show, even if the ad group is active. The script lists them with campaign, ad group, and headline.

4. Zero-Impression Keywords
Keywords with 0 impressions in the last 30 days. These may be too restrictive, have low search volume, or be poorly targeted.

If historical data is not available in your account, this check is skipped automatically.

Example Report
You will receive an email with a report like this:

🔴 Dead Campaigns
Summer_Sale (Enabled)

Winter_Collection (Paused)

🟠 Empty Ad Groups
Campaign	Ad Group	Ads	Keywords
Summer_Sale	Women_Footwear	0	5
Winter_Collection	Men_Jackets	3	0
🚫 Disapproved Ads
Campaign	Ad Group	Ad ID	Headline
Summer_Sale	Women_Footwear	12345	Buy Summer Shoes
Winter_Collection	Men_Jackets	67890	Winter Jackets Sale
🔎 Keywords with 0 impressions (last 30 days)
Keyword	Campaign	Ad Group
red high heels	Summer_Sale	Women_Footwear
winter parka	Winter_Collection	Men_Jackets
If everything is clean:

text
✅ All clean! No dead or empty entities detected.
Configuration
Recipient email – change RECIPIENT to your own email address

Date range – zero-impression keywords are checked for LAST_30_DAYS

Requirements
Google Ads account with scripting enabled

Google account for receiving email reports

Historical data access – if unavailable, zero-impression keyword check is skipped

Notes
The script only reads data — it makes no changes to your account

Safe to run in Preview mode

Useful for regular account health checks and audits

License
MIT — free to use and modify. Attribution appreciated.

Need a Custom Script?
If you need a tailored automation for your Google Ads account, contact me via Upwork.
