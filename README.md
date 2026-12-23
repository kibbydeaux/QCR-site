# The Quan C. Randall Foundation for Hope & Healing

Website for **qcrfoundation.com**. Plain HTML and CSS, hosted free on GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | The homepage (all sections) |
| `styles.css` | Shared styles, phone layout and the mobile menu |
| `images/` | Photos of Quan |
| `favicon.svg` | The Q logo shown in the browser tab |
| `404.html` | Friendly "page not found" page, with crisis numbers |
| `CNAME` | Tells GitHub Pages to use qcrfoundation.com |

## Content status

All content is filled in. Donations go through Zeffy, with Cash App ($QCRStopSuicide) as a second option on the Donate card.

Vickie has approved the Our Story wording, and the foundation's 501(c)(3) status is confirmed (stated on the Donate card and in the footer).

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `qcrfoundation-site`.
2. Upload every file and the `images` folder to the root of the repository, keeping the same names.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select **main** and **/ (root)**. Save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/qcrfoundation-site/`. Check it on a phone and a computer.

## Connect qcrfoundation.com

Vickie's domain came with Google Workspace. Its DNS settings are managed wherever the domain is registered (check her Google Admin console under **Account → Domains → Manage domains**).

> **Important: don't touch the MX records.** They deliver her Google Workspace email. Only add the records below.

Add these DNS records:

| Type | Name / Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | YOUR-USERNAME.github.io |

Then:

1. In **Settings → Pages**, enter `qcrfoundation.com` as the custom domain (the `CNAME` file already contains it).
2. DNS changes can take from a few minutes up to 48 hours to work.
3. When GitHub says the DNS check passed, tick **Enforce HTTPS**.

Check GitHub's current custom-domain guide before you add the records, in case the addresses have changed: <https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site>

## Making updates

Edit the text in `index.html` on GitHub (the pencil icon) and commit. The live site updates within a minute or two.

## Crisis information on the site

Check these every so often to make sure they're still current:
- 988 Suicide & Crisis Lifeline: call or text 988, chat at 988lifeline.org
- Crisis Text Line: text HOME to 741741
- Veterans Crisis Line: dial 988 then press 1, text 838255, chat at veteranscrisisline.net
- Emergencies: 911
