> ❕ The document has been written based on Omise-Magento **v1.13** tested on Magento **v1.9.3.6** (latest version at the time).

If you have a plan to use any kind of **One Step Checkout** extensions for your Magento store. You are going to need to enable `One Step Checkout Support` option, otherwise the Credit Card payment method will not work properly.

**The steps are as follows:**

1. At the Magento admin top bar menu, go to `Omise > Module Setting`. You will be redirected to the Magento's payment method configuration page. Scroll down to the bottom of the page, you'll find Omise Payment Gateway.

2. At the `Credit Card` method, set `One Step Checkout Support` to `yes`.
  ![opc-step-1](https://user-images.githubusercontent.com/2154669/33301657-81c9af1e-d429-11e7-8cda-2377dd06c5e6.png)

...

Now you should be able to process Omise Credit Card payment method properly with your One Step Checkout extension.