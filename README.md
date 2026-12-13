# ETF Savings Calculator

A simple calculator for people new to investing. It shows how a starting amount plus a fixed monthly investment in ETFs could grow over the years.

It is a single file (`index.html`) with no build step and no external libraries, so it runs anywhere, including GitHub Pages.

## What it does

1. **How much do you invest?** Sliders for the starting amount, the monthly amount and the number of years.
2. **How fast could it grow?** Pick one of three growth assumptions, or type your own yearly growth for each fund:
   - **Long-term average** (the default): based on 20–25 years of history, adjusted down where the last decade was unusually strong
   - **Last 10 years**: optimistic
   - **Careful**: about 2% a year below the long-term average

   | Fund | Careful | Long-term average | Last 10 years |
   |---|---|---|---|
   | All-World | 5.5% | 7.5% | 11.6% |
   | Nasdaq-100 | 6.5% | 9.0% | 19.0% |
   | Europe ESG | 5.0% | 6.5% | 9.0% |
   | Emerging Markets | 5.0% | 6.5% | 8.8% |
   | ING Dynamic | 3.5% | 5.0% | 8.0% |
3. **Which funds?** Choose one or several funds:
   - Amundi Prime All Country World
   - Amundi Core Nasdaq-100
   - Amundi MSCI Europe ESG Selection
   - Amundi Core MSCI Emerging Markets
   - ING Portfolio Dynamic

   Split your money **by %**, or set **€ per fund** (a monthly amount and a starting amount for each fund).

**Results:**
- The final value, how much you put in, and how much it grew, with a plain-language summary
- A chart showing your own money versus growth, with a "better / worse years" range (±3% per year)
- A per-fund table
- A short "Good to know" section for beginners
- A "Copy link to my plan" button that saves your plan in the URL

Fund fees are already included in the growth rates. Broker fees and taxes are left out to keep it simple.

---

## Put it online with GitHub Pages (about 5 minutes)

### Option A: in the browser (no software needed)

1. **Open your repository** on github.com, or create a new one with **New repository**. Give it a name such as `etf-calculator` and set it to **Public**. (GitHub Pages on a free account needs a public repository.)
2. **Upload the files.** Click **Add file → Upload files**, drag in `index.html` (and this `README.md`), then click **Commit changes**.
   - `index.html` must sit in the **root** of the repository, or in a `/docs` folder if you prefer that.
3. **Turn on Pages.** Go to **Settings → Pages** (in the left sidebar under "Code and automation").
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Under **Branch**, choose `main` and the folder `/ (root)` (or `/docs`), then click **Save**.
4. **Wait 1–2 minutes** and refresh the Pages settings page. It will show:
   `Your site is live at https://<your-username>.github.io/<repository-name>/`
5. Open that link. The calculator is online, and you can share the link with anyone.

### Option B: from the command line (git)

```bash
# clone your existing repo (or create one on github.com first)
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>

# copy index.html and README.md into this folder, then:
git add index.html README.md
git commit -m "Add ETF savings plan calculator"
git push origin main
```

Then do step 3 from Option A (Settings → Pages → Deploy from a branch → `main` / root).

### If your repository already has a website

Put the calculator in a subfolder, for example `calculator/index.html`. It will then be available at
`https://<your-username>.github.io/<repository-name>/calculator/`.

### Updating the calculator

Edit `index.html` (on github.com click the file, then the pencil icon), and commit. GitHub Pages republishes automatically within a minute or two. If you still see the old version, do a hard refresh (Ctrl+F5, or Cmd+Shift+R on a Mac).

### Optional: use your own domain

In **Settings → Pages → Custom domain**, enter your domain (for example `calc.example.be`). Then add a `CNAME` DNS record at your domain provider that points to `<your-username>.github.io`. Tick **Enforce HTTPS** once it becomes available.

---

## Test it locally

Double-click `index.html` and it opens in your browser. No server is needed.

---

## Change the funds or the defaults

All fund data sits at the top of the `<script>` block in `index.html`:

```js
const FUNDS = [
  {id:'acwi', name:'Amundi Prime All Country World', short:'All-World', isin:'IE0003XJA0J9',
   desc:'About 3,200 companies from all over the world...', risk:'Medium risk', hist:11.6, avg:7.5, caut:5.5},
  ...
];
```

- `avg` is the yearly growth used by "Long-term average", the default (in %, after fund fees).
- `hist` is the yearly growth used by "Last 10 years".
- `caut` is the yearly growth used by "Careful".
- `desc` and `risk` are the texts shown on the fund card.

To add a fund, copy a line and give it a new unique `id`. Then add a colour for it in the CSS at the top of the file (for example `--f-myid:#6a4ce2;`), in both the light and the dark block.

The starting values (€5,000 to start, €250 a month, 20 years, 100% All-World) are in the `defaults()` function. The ±3% range is set by `const BAND = 3;`.

**Disclaimer:** this is a simple estimate with the same growth every year. Real markets go up and down. It is for learning, not financial advice.
