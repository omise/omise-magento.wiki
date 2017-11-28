> ❕ The document has been written based on Omise-Magento **v1.13** tested on Magento **v1.9.3.6** (latest version at the time).

Here is an approach to install **Omise-Magento** extension to your Magento store.

- [Manually](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Installation-Instruction#manually)
- ~Magento Connect Store~

### Manually

The steps below shows how to install the extension manually.

1. Download and extract a zip file from [Omise-Magento](https://github.com/omise/omise-magento/archive/v1.13.zip) repository to your `local machine` (or directly to your server).
    ![screen shot 2017-05-11 at 16 44 19](https://cloud.githubusercontent.com/assets/2154669/25943162/2ed21e12-3669-11e7-9b3d-00570f04c306.png)

2. Locate to `/src` directory and copy **all files** into your root directory of your **Magento Project**.

    ![copy-to-root-folder](https://user-images.githubusercontent.com/2154669/33193700-1cfe8764-d0fd-11e7-8fcb-bd281c8e0e66.png)

3. That's it! Your installation is now completed. To check the installation result, open your **Magento admin page**. You will see `Omise` menu on the top bar menu of your admin page.  
    ![omise-magento-install-manual-02](https://cloud.githubusercontent.com/assets/2154669/23206424/303e5382-f920-11e6-89a0-b4265371a2c3.png)

4. **If** the Omise menu does not appear, try clearing Magento store caches. Go to `System > Cache Management`. Then, `Flush Magento Cache`.
    ![omise-magento-install-manual-03](https://cloud.githubusercontent.com/assets/2154669/23206201/57f1c34c-f91f-11e6-83a5-a2de34c873b0.png)

    ![omise-magento-install-manual-04](https://cloud.githubusercontent.com/assets/2154669/23206320/c539ac9e-f91f-11e6-803d-7eb7a29bf8e2.png)

---

### Next

[Setup Omise Extension](https://github.com/omise/omise-magento/wiki/Magento-Open-Source-1.x-series-:-Setup-Extension) to enable Omise payment gateway in your Magento store.