Magento Open Source 1.x series : Credit Card 3-D Secure payment

> ❕ The document has been written based on Omise-Magento **v1.13** tested on Magento **v1.9.3.6** (latest version at the time).

In order to process a payment with [3-D Secure](https://www.omise.co/fraud-protection#3-d-secure). You have to prepare 2 things:
- Your Omise account have to [enable the 3-D Secure feature](https://www.omise.co/does-omise-support-3dsecure).
- Enable the `3-D Secure support` option at Magento's payment setting page.

> **Important!** Please consider the use case table below carefully to fully understand all of possibilities that may happen while you setting up the 3-D Secure payment.

| 3-D Secure config on Omise account | 3-D Secure config on Magento | Result                                                                                                                                       |
| ---------------------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **E**nabled                        | **E**nabled                  | ✅ Process a charge with 3-D Secure strategy                                                                                                 |
| **D**isabled                       | **D**isabled                 | ✅ Process a normal charge                                                                                                                   |
| **D**isabled                       | **E**nabled                  | ✅❕Process a normal charge but buyer will be redirected out to the `authorize_uri` once, then, immediately redirect back to a `return_uri` |
| **E**nabled                        | **D**isabled                 | ❌ Break! all charge transactions will be failed                                                                                             |

The steps below assumed that you are using a **enabled 3-D Secure config on Omise account** to process a payment.