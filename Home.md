We have got two features so far. Both of them are **automatically enabled** upon plugin activation.

## 1. Intuitive Variations UI

[View Image](http://cdn.setyono.net/edjewoo/variation.jpg)

- All Attributes are automatically set for Variation.
- You can set Global price. All variations with empty price will follow.

## 2. Clean Checkout Design

[View Image](http://cdn.setyono.net/edjewoo/checkout-02.jpg)

- Works on all theme.
- Might not work with all plugins, we didn't modify any core functionality, we only changed the placement and add extra wrapper here and there.
- If you want to add your own CSS, enqueue yours with priority of 1001 or more.
  
  ```php
    add_action('wp_enqueue_scripts', 'my_enqueue_scripts', 1001);

    function my_enqueue_scripts($hook) {
      wp_enqueue_style('my-checkout', get_template_directory_uri() . '/assets/css/custom-checkout.css');
    }
  ```
    