There are 2 approaches in order to install Omise-Magento extension into your Magento store.

- [Manually](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Installation-Instruction#manually)
- [Magento Connect Store](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Installation-Instruction#magento-connect-store)

### Manually

The steps below shows how to install the extension manually.

1. Download and extract a zip file from [Omise-Magento](https://github.com/omise/omise-magento/archive/v1.11.zip) to your `local machine` (or directly to your server).
    ![screen shot 2017-05-11 at 16 44 19](https://cloud.githubusercontent.com/assets/2154669/25943162/2ed21e12-3669-11e7-9b3d-00570f04c306.png)

2. locate to `/src` directory and copy **all files** into your root directory of your **Magento Project**.

3. Your installation is now completed. To check the installation result, open your **Magento admin page**.  
    If everything goes well, you will see `Omise` menu on the top bar menu of your admin page.  
    ![omise-magento-install-manual-02](https://cloud.githubusercontent.com/assets/2154669/23206424/303e5382-f920-11e6-89a0-b4265371a2c3.png)

4. If you cannot see the `Omise` menu, try clear Magento store caches by going to `System > Cache Management`. Then, `Flush Magento Cache`.
    ![omise-magento-install-manual-03](https://cloud.githubusercontent.com/assets/2154669/23206201/57f1c34c-f91f-11e6-83a5-a2de34c873b0.png)

    ![omise-magento-install-manual-04](https://cloud.githubusercontent.com/assets/2154669/23206320/c539ac9e-f91f-11e6-803d-7eb7a29bf8e2.png)


### Magento Connect Store

The steps below shows how to install Omise-Magento via Magento Connect Store.

1. From your admin page, go to `System > Magento Connect > Magento Connect Manager`.
    ![omise-magento-install-magento-connect-01](https://cloud.githubusercontent.com/assets/2154669/25944076/335ba96e-366c-11e7-876b-703524dbb008.png)

2. You will be redirected to the Magento extension manager page, log in to the page with your Magento admin account.
    ![omise-magento-install-magento-connect-02](https://cloud.githubusercontent.com/assets/2154669/25944380/4b89407c-366d-11e7-89b2-5470d58fb503.png)
    ![omise-magento-install-magento-connect-03](https://cloud.githubusercontent.com/assets/2154669/25944314/0e93de2a-366d-11e7-9ce4-292131fe9494.png)

3. In order to install the extension, you will need to insert an extension key to the manager page. To get an extension key, locate to https://www.magentocommerce.com/magento-connect/omise-1.html page.  
    In this page, click at the "Install Now" button to get an extension key (Magento log in required).
    ![omise-magento-install-magento-connect-04](https://cloud.githubusercontent.com/assets/2154669/25944534/d9c69718-366d-11e7-9b94-bd7f5e8fadb6.png)
    ![omise-magento-install-magento-connect-05](https://cloud.githubusercontent.com/assets/2154669/25944677/62519538-366e-11e7-9e6d-e2ff735613eb.png)

4. Insert an extension key that you've gotten from the step 3 into the "Install New Extensions" field at Magento Extension Manager page, then click **"Install"** button.

5. Magento will show an extension dependency after you click "Install" button, please review and then click **"Proceed"** button.
    ![omise-magento-install-magento-connect-06](https://cloud.githubusercontent.com/assets/2154669/25945313/a5f72df0-3670-11e7-9c71-7991019a22f4.png)
    ![omise-magento-install-magento-connect-07](https://cloud.githubusercontent.com/assets/2154669/25945491/487136fc-3671-11e7-9937-198801404f7c.png)

6. Your installation is now completed. If you refresh the Magento Extension Manager page, you will see the new Omise extension item appears in the extension list table. Also to check the installation result, open your **Magento admin page**. If everything goes well, you will see `Omise` menu on the top bar menu of your admin page.  
    ![omise-magento-install-magento-connect-08](https://cloud.githubusercontent.com/assets/2154669/25945628/d0e25e62-3671-11e7-8166-389369b14d75.png)
    ![omise-magento-install-magento-connect-09](https://cloud.githubusercontent.com/assets/2154669/23206424/303e5382-f920-11e6-89a0-b4265371a2c3.png)

---

### Next

[Setup Omise Magento Extension](https://github.com/omise/omise-magento/wiki/Magento-CE-1.x-series-:-Setup-Omise-Magento-Extension) to enable Omise payment gateway in your Magento store.