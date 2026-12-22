# Top search results for "SEO for contractors"

A small Cypress script that searches Google for "SEO for contractors" and prints the names of the first ten results.

## Setup

You need Node.js, npm and Chrome.

```sh
git clone https://github.com/awais-manzoor110/Top-search-result-for-SEO-contractor.git
cd Top-search-result-for-SEO-contractor
npm ci
```

## Run

```sh
npm run Top-Ten-Result
```

The script depends on class names in Google's results page. Google changes these and may show a consent page or CAPTCHA, so the selector can need updating.

## Example result

![Example output](cypress/fixtures/Result.png)
