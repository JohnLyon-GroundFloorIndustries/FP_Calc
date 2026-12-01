# Flora Pacifica wedding flower estimator

An interactive calculator that lets couples price their wedding flowers and see, for every piece, the **raw materials** cost and the **Flora Pacifica services** cost as separate numbers, plus setup, delivery, the $8,000 event minimum (before tax) and sales tax.

**Live site (passphrase required):** https://johnlyon-groundfloorindustries.github.io/FP_Calc/

> **Status: private prototype.** All rates are placeholders.

## Access

`index.html` in this repo is **encrypted** (AES-256, via [StatiCrypt](https://github.com/robinmoisson/staticrypt)). Opening it, locally or on GitHub Pages, shows a passphrase prompt. The calculator only appears after the correct passphrase is entered. The passphrase is not stored in this repo; ask the owner for it.

"Remember me" keeps a visitor signed in on that browser for 30 days.

## Updating the calculator

The readable source is kept outside this repo. To change rates or design:

1. Edit the source `index.html` (all rates are in the `CONFIG` block in the script).
2. Re-encrypt it:
   ```bash
   npx staticrypt@3.5.4 index.html -p '<passphrase>' --short -d out --remember 30
   ```
3. Replace `index.html` in this repo with `out/index.html` and commit.

Changing the passphrase works the same way: re-encrypt with the new one.

## Hosting on GitHub Pages

Settings → Pages → Source: **Deploy from a branch**, `main`, `/ (root)`. The site appears at `https://johnlyon-groundfloorindustries.github.io/FP_Calc/` behind the passphrase prompt.

## Before going live publicly

- [ ] Replace every placeholder rate with real numbers
- [ ] Confirm WA sales tax rates and taxability with a CPA
- [ ] Confirm brand colors, fonts and logo
- [ ] Remove the "Prototype for review" banner and the "Studio rates" owner panel
- [ ] Decide what "send us my estimate" does
- [ ] Decide whether the public version should stay passphrase-protected (a Showit embed of a protected page will also ask visitors for the passphrase)
