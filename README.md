# PaySum for WordPress

Put an existing PaySum payment link on a WordPress page.

Copy `paysum-checkout/` into `wp-content/plugins/`, activate **PaySum Checkout**, then add a shortcode to a page:

```text
[paysum_checkout url="https://your-store.mypaysum.io/checkout"]
```

Use the full link from your PaySum dashboard. No API key is needed.

## Check the published page

The shortcode accepts HTTPS links on a single store subdomain such as `studio.mypaysum.io`. A custom domain, a URL with an explicit port or a link to `checkout.paysum.io` will produce an empty result. Check the original link before editing your theme.

To change the button text, add `label="Buy the workbook"` inside the shortcode. View the published page while signed out and check the item and price after following the link. For an embedded form, see the [website checkout options](https://help.paysum.io/help/sell-on-website). You can also [set a buyer support contact](https://help.paysum.io/help/checkout) for the checkout page.
