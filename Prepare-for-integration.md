The Adobe Experience Platform Connector for Magento customers allows merchants to deploy a baseline eCommerce implementation of Adobe Analytics and Adobe Target in a matter of hours. To accomplish this, the connector uses APIs from Adobe Experience Platform Launch, Adobe's tag and SDK management system.

This documentation walks you through the necessary steps to deploy Adobe Analytics, Adobe Target, Launch, and an eCommerce data layer using the Adobe Experience Platform Connector on your Magento property.

## Prerequisites

Before you begin, please ensure you have met the following requirements:

* Adobe I/O account
* Access to Adobe Experience Platform Launch APIs
* Access to either Adobe Analytics or Adobe Target
* Magento version 2.3 or later installed

Membership Required: The free way to gain access to Launch, become an Exchange community member. 
* For more information see [Company Setup](https://developer.adobelaunch.com/extensions/submissions/company-setup/)
* Click this link to register for the [Exchange Partner Program](https://partners.adobe.com/exchangeprogram/experiencecloud/prereg.html).

Required Admin Access: Only Experience Cloud Organization Administrators can create integrations in Adobe I/O for this purpose. This is different than being an Admin in a particular product, like Analytics. If you create an integration and you see the Launch product button grayed out, please confirm with your support team that you are and Administrator for your Experience Cloud Organization or contact the Administrator in your company.


## Getting started

The purchase of any Adobe Experience Platform solution provides access to Launch. This access allows you to deploy Adobe Analytics or Adobe Target through the Adobe Experience Platform Magento Extension.

* Adobe Experience Platform Launch - Required to deploy Adobe Analytics or Adobe Target
* Adobe Analytics - Required to deploy Adobe Analytics with Launch
* Adobe Target - Required to deploy Adobe Target with Launch

To integrate, complete the following steps:

1.	[Generate keys](https://github.com/magento/aep-launch/wiki/Generate-keys) – Create a public/private key pair for the integration to leverage APIs.
2.	[Create the Launch API integration](https://github.com/magento/aep-launch/wiki/Create-the-Launch-API-integration) – Create the integration in Adobe I/O, add Adobe services, and generate the JWT. Use this information to configure and connect with Magento.
3.	[Configure the Adobe Experience Platform extension](https://github.com/magento/aep-launch/wiki/Configure-the-Adobe-Experience-Platform-extension) – In the Magento Admin, configure setting the API connection, provision your Launch Property, and finally enable the module.

We recommend opening a text editor of your choice to easily copy and collect data for the generated keys, Adobe I/O, and Magento. This may help with the process.
