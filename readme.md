download and install `Wordpress`
* run `docker compose up -d`

in `wordpress/wp-content/plugins/`
* download `WooCommerce` from https://wordpress.org/plugins/woocommerce/
* git clone git@github.com:tobiaszimmermann1/pot-plugin.git

in `wordpress/wp-content/plugins/pot-plugin/`
* run `npm install` to install js pot-plugin dependencies
* run `composer install` to install pot-plugin dependencies
* run `npm run start` to auto-build react

in `Wordpress` on http://localhost/wp-admin/
* activate plugins `WooCommerce` and `POT Plugin`
* create a page containing `[foodcoop_addtocart]`

in `foodcoop plugin`
* enable `self checkout`
* import data/produkte xlsx
* mark all products as self-checkout products
* mark weighed products as weighed products

ln -s wordpress/wp-content/plugins/pot-plugin pot-plugin