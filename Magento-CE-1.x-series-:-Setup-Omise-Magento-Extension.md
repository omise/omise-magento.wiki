In order to start accept payment with Omise payment gateway, you have to enable the extension from Magento's configuration page, at the payment method section. And setup your Omise public and secret keys to your store.

This document will walk you through the steps in setting Omise-Magento and enable the module.

- [Enabling Omise Extension](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Setup-Omise-Magento-Extension#enabling-omise-extension)
- [Setup Omise's public/ secret keys](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Setup-Omise-Magento-Extension#setup-omises-public-secret-keys)

### Enabling Omise Extension

1. At the admin top bar menu. Click `Omise > Module Setting`. You will be redirected to the Magento's payment method configuration page. Scroll down to the bottommost of the page, you will see Omise Payment Gateway section there.
    ![enabling-omise-extension-01](https://cloud.githubusercontent.com/assets/2154669/25946731/a00f6c62-3676-11e7-8a88-9d5483c88c4a.png)

2. If you would like to process a payment with the credit card method, click the "Credit Card" box, or click "Internet Banking" box for [internet banking](https://www.omise.co/offsite-payment) method.

3. Set `Enabled` option to `yes`, then, click **"Save Config"** button at the top menu.

For the rest configuration, the details are as below:

Option             | Description
------------------ | -----------
Payment Action     | Whether Authorize only or Authorize and Capture. To determine automatically capture when create a charge.
3-D Secure support | Enable 3-D Secure (this config is not related to the Omise account, merchants still have to contact to Omise support to enable the 3-D Secure payment on their account).
New order status   | Set a new order status whether Pending or Processing.

### Setup Omise's public/ secret keys

In order to make a charge with Omise, you have to link the store to your Omise account by using your [credentials](https://www.omise.co/api-authentication) (public and secret keys):

1. At the admin top bar menu. Click `Omise > Keys Setting`. You will be redirected to the Omise module setting page.
2. In this page you can set your `Omise Keys`. Anyway if you want to test Omise service integration, you can enable *test mode* by clicking `Enable test mode`. Your Magento will then process orders with your test keys.
    <p align="center"><a alt="omise-magento-keys-setup-01" href='https://cloud.githubusercontent.com/assets/2154669/23207427/d9a3da98-f923-11e6-9e4a-3b588be9b0d8.png'><img title="omise-magento-install-manual-04" src='https://cloud.githubusercontent.com/assets/2154669/23207427/d9a3da98-f923-11e6-9e4a-3b588be9b0d8.png' /></a></p>