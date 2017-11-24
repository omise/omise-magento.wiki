Setup and enable Omise Magento extension to start accepting payments through Omise payment gateway. This document will walk you through the steps in setting up Omise-Magento and how to enable the extension.

- [Setup Omise's public/ secret keys](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Setup-Extension#setup-omises-public-secret-keys)
- [Enabling Omise Extension](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Setup-Extension#enabling-omise-extension)

## Setup Omise's public/ secret keys

Before creating a charge with Omise, you will first have to link your store with your Omise account. This is done using your [credentials](https://www.omise.co/api-authentication) (public and secret keys):

1. Go to your [`Omise Dashboard > Keys`](https://dashboard.omise.co/test/keys) page. In this page, you will see that there are 2 keys, **public key** and **secret key** that you are going to need to copy and paste it into Omise-Magento extension.
    ![keys](https://user-images.githubusercontent.com/2154669/33195194-31b6d764-d108-11e7-8adb-816b6cf50289.png)

2. Back to Magento admin page. At the admin top bar menu, click `Omise > Keys Setting`. You will be redirected to the Omise module setting page.
    ![setup-omises-public-secret-keys-01](https://cloud.githubusercontent.com/assets/2154669/23207427/d9a3da98-f923-11e6-9e4a-3b588be9b0d8.png)

3. Fill the form with your Omise's public/ secret keys. Once done, **click "Save"**.

4. Enabling Test Mode will mean that all transactions are processed using your test keys. All that happens are in the test environment, no actual transactions processed

### Enabling Omise Extension

1. At the admin top bar menu, click `Omise > Module Setting`. You will be redirected to the Magento's payment method configuration page. Scroll down to the bottom of the page, you'll find Omise Payment Gateway.
    ![enabling-omise-extension-01](https://cloud.githubusercontent.com/assets/2154669/25954416/6ff5ba58-3690-11e7-9869-3c41349d2a67.png)

2. You have 2 options. To accept credit card payments, click on "Credit Card". To accept [Internet Banking](https://www.omise.co/offsite-payment) payments, click "Internet Banking".

3. Set `Enabled` to yes. Then **"Save Config"** at the top menu.

Here's the details for configurations.

Option             | Description
------------------ | -----------
Payment Action     | Whether Authorize only or Authorize and Capture. To determine automatically capture when create a charge.
3-D Secure support | Enable 3-D Secure (this config is not related to the Omise account, merchants still have to contact to Omise support to enable the 3-D Secure payment on their account).
New order status   | Set a new order status whether Pending or Processing.
Card type support  | Allows the credit card type to be able to proceed a payment at the checkout form.  _Note, this option is just to add a validation on a Magento checkout form, it does not related to card processing on Omise payment gateway._

...

Now if you go through the Magento checkout process, you will see Omise payment methods there.

![setup-omises-public-secret-keys-02](https://cloud.githubusercontent.com/assets/2154669/25947545/1027fce6-367a-11e7-888f-72707cd116d0.png)

> ⚠️ Note that `test key` and `live key` are different.  
> Test key is for you to test an integration and to make sure that your business flow works correctly with Omise services.  
> Once you ready, you will use `live key` instead.

---

### Next

Learn how to [make a first charge on credit card]() via Omise payment gateway.