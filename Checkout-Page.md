![Edje Woo - New Checkout Page](http://cdn.setyono.net/edjewoo/wch-checkout.jpg)

We replace your checkout page with our own design that's optimized for clarity and high conversion. Works on all theme and should play well with most plugins.

### 1. Add / Change Logo

To change Logo, go to Appearance > Customize > Site Identity and upload it there. Size is flexible, but square-ish shape are recommended.

If it's not found, add this code to your theme's **functions.php**:

```php
add_action('after_setup_theme', function() {
  add_theme_support('custom-logo');
});
```

### 2. Add / Change Top Banner

To change Top Banner, go to Pages > Checkout and upload it as Featured Image. Recommended size is 1600 x 200 JPG.

### 3. Add Legal link on Footer

In footer area, you can find Copyright info. You can add Privacy Policy and Terms link there.

Go to Pages > Checkout then add these two Custom Fields: `checkout_privacy` and `checkout_tnc`, it will be shown afterward.

![WC Edje - Legal Links](http://cdn.setyono.net/edjewoo/wch-legal-setting.jpg)