# Harbor for Gemini CLI

Harbor connects Gemini CLI to your Shopify store. Ask about products, stock, orders and sales, or have it edit prices, SEO
text, discounts, pages and blog posts.

By default, a change shows the old and the new values before it is saved. You can also make changes wait for your approval
in Shopify admin. Most changes can be undone later from the activity log.

## What you need

1. **The Harbor app in your Shopify store.** It is on the [Shopify App Store](https://apps.shopify.com/harbor), and there
   is a free plan.
2. **Gemini CLI** on a computer with a web browser.

## Install

```
gemini extensions install https://github.com/peerwarebusiness/harbor-extension
```

Gemini CLI shows what the extension adds and asks you to confirm. Then start Gemini CLI and connect it to your store:

```
/mcp auth harbor
```

Your browser opens Shopify, and Harbor asks you to approve the connection inside your admin. Nothing can use your store
before that.

Harbor signs in to the store you used last in Shopify. If you have more than one store, copy the address of the right one
from Harbor's Home page in that store, and add it yourself. Your own setting comes before the one in this extension:

```
gemini mcp add --scope user --transport http harbor <address from Harbor's Home page>
```

## What it adds

The connection to Harbor, and thirteen skills for everyday store work. Gemini CLI uses a skill when your request fits it.

| Skill | What it does | Changes the store |
| --- | --- | --- |
| `bulk-price-change` | Raises, lowers or rounds many prices at once, or takes a price list | Yes. It shows you the changes first |
| `discount-codes` | Lists the codes and how often each was used, creates one, or switches old ones off | Only if you ask for a change |
| `inventory-update` | Takes a stock count or a delivery and updates the quantities | Yes. It shows you the changes first |
| `sales-report` | Reports any period in the last 60 days next to the one before | No |
| `open-orders` | Lists what still has to be shipped or paid, oldest first | Only if you ask for a tag |
| `blog-post-writer` | Writes a post from your own products and keeps it as a hidden draft | Yes. It shows you the post first |
| `store-checkup` | Finds missing descriptions, weak search titles, images without alt text and sold-out products | Only if you accept a suggested fix |
| `seo-tune-up` | Writes search titles and descriptions where they are missing or too long | Yes. It shows you the changes first |
| `product-descriptions` | Rewrites descriptions in one tone and keeps the facts | Yes. It shows you the changes first |
| `image-alt-text` | Writes alt text for images that have none | Yes. It shows you the changes first |
| `low-stock-report` | Lists what runs out first, based on recent sales | No |
| `weekly-sales-brief` | Compares the last seven complete days with the week before | No |
| `plan-a-sale` | Prepares lower prices or a discount code, and says how to end the sale | Yes. It shows you the changes first |

The extension is these thirteen text instructions and one connection, to `https://harbor.peerware.site/mcp`. It runs no code on
your computer and connects to nothing else. Gemini's requests go to Harbor, which carries them out in your Shopify store.
The [privacy policy](https://harbor.peerware.site/privacy) says what Harbor stores, and for how long.

## Things to ask

- What were my ten best sellers in the last 30 days, and how many of each do I have left in stock?
- Go through my active products and list the ones with no SEO title or no SEO description.
- Lower the prices in my Summer collection by 15%, end them in .99, and show the old price next to the new one. Show me
  every old and new price first.

More are on the [prompts page](https://harbor.peerware.site/ai-prompts-for-shopify).

## What Harbor can and cannot do

- You choose for each area of the store: off, read only, or read and edit. Everything starts as read only.
- Customer names, email addresses, phone numbers and street addresses are not passed to Gemini. Order notes, tags,
  discount codes and tracking numbers are passed as written.
- Orders go back 60 days.
- It does not change themes, refund, cancel or ship orders, or send emails.
- Requests made in advanced mode, an option on the largest plan that is off by default, cannot be undone.

## Help

Read [Harbor's guide](https://harbor.peerware.site/docs#gemini-cli) or open an issue here. Please keep store data out of
issues. To report a security problem, follow the [privacy policy](https://harbor.peerware.site/privacy#security) instead.

To take the extension off your computer, run `gemini extensions uninstall harbor`. To end its access to the store, choose
Disconnect on Harbor's Connections page in Shopify admin. That takes effect at once.

The files here are under the MIT license. Harbor is made by Peerware Ltd. It is an independent product, not affiliated
with or endorsed by Shopify, Google, Anthropic or OpenAI.
