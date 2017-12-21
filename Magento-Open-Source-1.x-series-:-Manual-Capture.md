> ❕ The document has been written based on Omise-Magento **v1.8** tested on Magento **v1.9.3.2** (latest version at the time).

One of Omise feature is to **authorize a credit card without settling a payment**.  
This will help you to be able to control your order/business flow as you prefer (some stores might want to `capture a payment` once the product arrives, for example).

At the Magento admin order detail page, you will see the **"Invoice"** button at the top-right corner of the page. Also, if you take a look at the **Comments History** section, you will see there is a history message **"Authorized amount of ..."** with **processing** status.

![003](https://user-images.githubusercontent.com/2154669/34245479-a1bb77ea-e65c-11e7-9517-7fe661e2ae39.png)

Those indicate that the order has been placed using credit card as a payment method. The next thing you need to do in order to complete the order flow is to **capture a payment**.  

This document will guide you how to do manual capture an authorized charge (which will automatically create an invoice).

1. Click **Invoice** button (see the screenshot above). You will be redirected to the invoice summary page.

2. At the bottommost of the page, you will see **"Submit Invoice"** button. Make sure that **Amount** option is set to **"Capture Online"**. Then, click **Submit Invoice**.

  ![004](https://user-images.githubusercontent.com/2154669/34245535-d82776ee-e65c-11e7-8397-f9dcb4a1e276.png)

3. We just done! Now back to the order detail page, at the **Comments History** section. There will be a new history **"Captured amount of ... online"**.

  ![006](https://user-images.githubusercontent.com/2154669/34245985-375bc802-e65f-11e7-854f-a88e27d555e7.png)

4. If you check at the **"Invoices"** tab. There will be a new invoice with **"Paid"** status show at the invoice list table.

  ![screen_shot_2560-03-03_at_5 49 03_pm](https://user-images.githubusercontent.com/2154669/34246032-77882542-e65f-11e7-87bc-6c8910420402.png)

5. Let's take a look at Omise charge detail page. You will see that the captured status turned to **green** circle with **"manual"** label. Follows by a new request log made to **"/charges/chrg_id/capture"** api.

  ![005](https://user-images.githubusercontent.com/2154669/34246103-ba1a11b8-e65f-11e7-9b53-06bde9a63294.png)

---

#### Have question?

Feel free to visit our forum and leave your question there: https://forum.omise.co.