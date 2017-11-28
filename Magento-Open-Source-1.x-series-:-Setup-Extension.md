> ❕ The document has been written based on Omise-Magento **v1.13** tested on Magento **v1.9.3.6** (latest version at the time).

Setup and enable Omise Magento extension to start accepting payments through Omise payment gateway. This document will walk you through the steps in setting up Omise-Magento and how to enable the extension.

- [Setup Omise's public/ secret keys](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Setup-Extension#setup-omises-public-secret-keys)
- [Enabling Omise Extension](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Setup-Extension#enabling-omise-extension)

## Setup Omise's public/ secret keys

Before creating a charge with Omise, you will first have to link your store with your Omise account. This is done using your [credentials](https://www.omise.co/api-authentication) (public and secret keys):

1. Go to your [`Omise Dashboard > Keys`](https://dashboard.omise.co/test/keys) page. In this page, you will see that there are 2 keys, **public key** and **secret key** that you are going to need to copy and paste it into Omise-Magento extension.
    ![keys](https://user-images.githubusercontent.com/2154669/33195194-31b6d764-d108-11e7-8adb-816b6cf50289.png)

2. Back to Magento admin page. At the admin top bar menu, click `Omise > Keys Setting`. 

3. Fill the form using your Omise's public/ secret keys from the step1.

4. Enabling Test Mode means that all transactions are processed using your test keys. All that happens are in the test environment, no actual transactions processed. Once done, **click "Save"**.
    ![setup-omises-public-secret-keys-01](https://cloud.githubusercontent.com/assets/2154669/23207427/d9a3da98-f923-11e6-9e4a-3b588be9b0d8.png)

> ⚠️ Note that `test key` and `live key` are different.  
> Test key is for you to test an integration and to make sure that your business flow works correctly with Omise services. Once you ready, you will turn that `test mode` option off and use `live key` instead.

## Enabling Omise Extension

1. At the Magento admin top bar menu, click `Omise > Module Setting`. You will be redirected to the Magento's payment method configuration page. Scroll down to the bottom of the page, you'll find Omise Payment Gateway.
    ![screen shot 2560-11-24 at 12 31 37 pm](https://user-images.githubusercontent.com/2154669/33196731-b7b2e3fc-d113-11e7-80ca-04b18b446df6.png)

2. Here you will see 3 payment methods, Credit Card, Internet Banking, Alipay. Choose the payment method(s) you would like to proceed payment with.

3. Set `Enabled` option to `yes`. Then **"Save Config"** at the top menu. 

> ⚠️ Note that **Internet Banking** and **Alipay** are only available for merchants with a Thai-registered Omise account. If you aren't sure if your account can proceed those payment methods, please feel free to submit your 
>
> Also please be noted that **Internet Banking** and **Alipay** are optional payment methods. Please make sure with our support team (support@omise.co) that your account can process payment with those methods before you enable it.

...

Now if you go through the Magento checkout process, you will see Omise payment methods there.

![setup-omises-public-secret-keys-02](https://cloud.githubusercontent.com/assets/2154669/25947545/1027fce6-367a-11e7-888f-72707cd116d0.png)

---

### Next

Learn how to [make a first charge on credit card]() via Omise payment gateway.