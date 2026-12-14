# Paralelas: support and privacy pages

This is the small public website of Paralelas, the iPhone app. It has three pages:

| Page | Address |
| --- | --- |
| Home | https://palomagonzaleza.github.io/paralelas-soporte/ |
| Support | https://palomagonzaleza.github.io/paralelas-soporte/soporte.html |
| Privacy policy | https://palomagonzaleza.github.io/paralelas-soporte/privacidad.html |

The app opens the support and privacy pages from Settings → Help, and the App Store listing links to them, so **these addresses must not change**: don't rename or move `index.html`, `soporte.html` or `privacidad.html`.

Each page is a single file with Spanish first and English below (the English half is at `#en`, for example `.../privacidad.html#en`). A change to one half has to be made in the other too. The pages load nothing from outside: no scripts, fonts, images, forms or trackers.

Support is by email: **paralelassupport@gmail.com**.

## Publishing a change

There is nothing to build or run. GitHub Pages publishes whatever is on the `main` branch: when a change is merged into `main`, the site updates by itself, usually within a couple of minutes.

When the privacy policy changes, also change its "Última actualización" / "Last updated" line, in both halves.

## What to enter in App Store Connect

Checked against Apple's documentation on December 14, 2026 (links at the end). Apple changes its screens from time to time; if something below doesn't match what you see, trust Apple's page.

### The two addresses

| Field | What to enter |
| --- | --- |
| **Support URL** (required; part of the app version's information) | `https://palomagonzaleza.github.io/paralelas-soporte/soporte.html` |
| **Privacy Policy URL** (required for iPhone apps) | `https://palomagonzaleza.github.io/paralelas-soporte/privacidad.html` |

To set the Privacy Policy URL: in **Apps**, select the app → **App Privacy** in the sidebar → next to **Privacy Policy**, click **Edit** → enter the address → **Save**.

Apple asks that the Support URL include an easy way to contact you (App Review Guideline 1.5). The support page gives the email address above.

### App Privacy answers

In **Apps**, select the app → **App Privacy** in the sidebar → **Get Started**. You need the Account Holder, Admin or App Manager role.

1. To the question of whether you or your third-party partners collect data from this app, answer **Yes, we collect data from this app**.
2. Select these six kinds of data, and nothing else:

   | Group | Kind of data | What it is in Paralelas |
   | --- | --- | --- |
   | Contact Info | **Email Address** | The email of the account |
   | Contact Info | **Name** | The display name |
   | Financial Info | **Other Financial Info** | Entries, accounts, budgets, goals and funds |
   | User Content | **Photos or Videos** | The optional profile photo |
   | User Content | **Other User Content** | Notes, names of accounts and goals, the home |
   | Identifiers | **User ID** | The account's ID |

3. For **each** of the six, give the same answers:
   - Purpose: **App Functionality** only. Not Third-Party Advertising, Developer's Advertising or Marketing, Analytics, Product Personalization or Other Purposes.
   - Linked to the user's identity: **Yes**.
   - Used for tracking: **No**.
4. Look over the **Product Page Preview**, then click **Publish** and confirm.

These answers match the privacy policy and the app's own privacy declaration (`SpendSave/PrivacyInfo.xcprivacy` in the app's repository). If the app starts collecting something else, or adds advertising or analytics, the policy, that file and these answers all have to change together.

## The Issues tab

Support used to be through this repository's Issues tab. Now that it is by email, the tab can be turned off: in this repository on GitHub, **Settings → General → Features**, untick **Issues**.

## Apple's pages

- Support URL: https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information
- Privacy Policy URL: https://developer.apple.com/help/app-store-connect/reference/app-information
- Entering the App Privacy answers: https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy
- What each kind of data and purpose means: https://developer.apple.com/app-store/app-privacy-details/
- App Review Guidelines (1.5 and 5.1.1): https://developer.apple.com/app-store/review/guidelines/
