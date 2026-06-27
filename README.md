# Pain Biobank Website

Static public-facing website for the Pain Biobank research platform.

## Local Preview

Open `index.html` in a browser.

## GitHub Pages Setup

1. Create a public GitHub repository, for example `painbiobank`.
2. Upload all files in this folder to the repository root.
3. Go to repository `Settings` -> `Pages`.
4. Set source to `Deploy from a branch`.
5. Select branch `main` and folder `/root`.
6. Save.

## Custom Domain

This folder includes `CNAME` with:

```text
painbiobank.com
```

After GitHub Pages is enabled, configure the DNS records at your domain provider:

```text
A     @      185.199.108.153
A     @      185.199.109.153
A     @      185.199.110.153
A     @      185.199.111.153
CNAME www    lamar0615.github.io
```

Then enable `Enforce HTTPS` in GitHub Pages once DNS is verified.
