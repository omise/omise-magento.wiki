> ❕ The document has been written based on Omise-Magento **v1.8** tested on Magento **v1.9.3.2** (latest version at the time).

One of Omise feature is to **authorize a credit card without settling a payment**. This will help you to be able to control your order/business flow as you prefer (some stores might want to `capture a payment` once the product arrives, for example).

However, the plugin provided you a way to **capture** the payment within the Magento store and here is how to do manual capture an authorized charge.

At the Magento admin's order detail page, you will see the **"Invoice"** button at the top-right corner of the page. Also, if you take a look at **Comments History** section, you will see **"Authorized amount of ..."** with **processing** status.

![003](https://user-images.githubusercontent.com/2154669/34245479-a1bb77ea-e65c-11e7-9517-7fe661e2ae39.png)

1. Here we can capture an authorized charge by click **Invoice** button (see the screenshot above).

2. Once click, you will be redirected to the invoice summary page. At the bottommost of the page, you will see **"Submit Invoice"** button.
  Make sure that **Amount** option is set to **"Capture Online"**. Then, click **Submit Invoice**.

  ![004](https://user-images.githubusercontent.com/2154669/34245535-d82776ee-e65c-11e7-8397-f9dcb4a1e276.png)

3. Now back to the order detail page, at the **Comments History** section. Now you will see another comment, **"Captured amount of ... online"**

{F20044, size=full}

4. At the left sidebar, click **"Invoices"** menu. You will see a new invoice record there with **"Paid"** status. And an **Invoice** button is gone.

{F20034, size=full}

5. Let's take a look at Omise charge detail page. You will see that the captured status turned to **green** circle with **"manual"** label. Follows by a new request log made to **"/charges/chrg_id/capture"** api.

{F20038, size=full}

---

Next, let's talk about [[ Technical / Integration /  Magento / Magento 1 : 3-D Secure feature | "3-D Secure feature" ]].
In order to prepare for the next article, you have to have a **"3-D Secure enabled Omise account"** or please make sure that your current Omise account was already enabled 3-D Secure feature (contact Support team).