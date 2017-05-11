Enable and setup Omise Magento extension to start accepting payment with Omise payment gateway. This document will walk you through the steps in setting Omise-Magento and enable the extension.

- [Enabling Omise Extension](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Setup-Omise-Magento-Extension#enabling-omise-extension)
- [Setup Omise's public/ secret keys](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Setup-Omise-Magento-Extension#setup-omises-public-secret-keys)

### Enabling Omise Extension

1. At the admin top bar menu. Click `Omise > Module Setting`. You will be redirected to the Magento's payment method configuration page. Scroll down to the bottommost of the page, you will see Omise Payment Gateway section there.
    ![enabling-omise-extension-01](https://cloud.githubusercontent.com/assets/2154669/25954416/6ff5ba58-3690-11e7-9869-3c41349d2a67.png)

2. If you would like to process a payment with the credit card method, click the "Credit Card" box, or click "Internet Banking" box for [internet banking](https://www.omise.co/offsite-payment) method.

3. Set `Enabled` option to `yes`, then, click **"Save Config"** button at the top menu.

For the rest configuration, the details are as below:

Option             | Description
------------------ | -----------
Payment Action     | Whether Authorize only or Authorize and Capture. To determine automatically capture when create a charge.
3-D Secure support | Enable 3-D Secure (this config is not related to the Omise account, merchants still have to contact to Omise support to enable the 3-D Secure payment on their account).
New order status   | Set a new order status whether Pending or Processing.
Card type support  | Allows the credit card type to be able to proceed a payment at the checkout form.  _Note, this option is just to add a validation on a Magento checkout form, it does not related to card processing on Omise payment gateway._

### Setup Omise's public/ secret keys

In order to make a charge with Omise, you have to link the store to your Omise account by using your [credentials](https://www.omise.co/api-authentication) (public and secret keys):

1. At the admin top bar menu. Click `Omise > Keys Setting`. You will be redirected to the Omise module setting page.
    ![setup-omises-public-secret-keys-01](https://cloud.githubusercontent.com/assets/2154669/23207427/d9a3da98-f923-11e6-9e4a-3b588be9b0d8.png)

2. Fill the form with your Omise's public/ secret keys. Once done, **click "Save"** button.

3. You can click Enable Test mode to tell the plugin to process all of transactions with the test keys.

...

Now if you go through the Magento checkout process, you will see Omise payment methods there.

![setup-omises-public-secret-keys-02](https://cloud.githubusercontent.com/assets/2154669/25947545/1027fce6-367a-11e7-888f-72707cd116d0.png)

---

### Next

Learn how to [make a first charge on credit card]() via Omise payment gateway.