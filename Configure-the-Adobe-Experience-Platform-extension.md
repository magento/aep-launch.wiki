For the following steps, you need the information copied from [Collect data and configure JWT](https://github.com/magento/aep-launch/wiki/Create-the-Launch-API-integration#collect-data-and-configure-jwt-for-magento-integration). Complete the configuration in your Magento Admin using an administrator account.

Before enabling the module, configure the extension and launch provisioning. Then you can enable the integration between Adobe and Magento services.

## Configure the extension

To configure, you need to enter settings from the integration you created.

1.	Log into the Magento Admin.

2.	Click **Stores** > **Settings** > **Configuration**. Expand the **Adobe Experience Platform** tab.

3.	Click the **API Configuration** tab. Some default values may be displayed.

4.	Enter the copied information saved from the integration, required for Launch API integration:

    * **Adobe Org ID**: Enter the copied Organization ID.
    * **Client ID**: Enter the copied API Key (Client ID).
    * **Client Secret**: Enter the copied Client Secret.
    * **JWT (JSON Web Token)**: Enter the copied, generated JWT.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/admin1.png)

5.	For the **Launch Configuration**, enter a **Launch Property Name** (Required). This is the name for the Launch configuration, used during Launch Provisioning.

6.	For the **Datalayer Name**, keep the default value of “AppEventData” or change the name for the JavaScript variable used for the datalayer.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/admin2.png)

7.	For the **Adobe Analytics Configuration**, enter the report suite IDs for reports you would like to associate with this deployment. If left empty, default IDs will be used.

    * **Production Report Suite ID**
    * **Staging Report Suite ID**
    * **Dev Report Suite ID**

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/admin3.png)

8.	Click **Save Config**.

**Important**: You cannot create and provision the Launch property until this configuration is saved.

Your Launch property is created, data layer is installed, Adobe Analytics and Target have been deployed and are ready to use.

## Launch provisioning

With the API integration configured, provision the Launch property. You must have fully configured and saved the configuration or the option will not be active.

1.	Click the **Launch Provisioning** tab.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/launch1.png)

2.	Click **Create Launch Property**. A series of actions begin, displaying each step through the process of generating the property. This may take some time.

3.	When complete, a success message displays with additional information.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/launch2.png)

To view your environments and complete additional steps, click the link in the success message. Adobe Launch opens to the environments for under the **Launch Property Name** you configured. For more information on Adobe Launch, see the [Getting Started Guide](https://docs.adobelaunch.com/getting-started).

![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/launch3.png)

## Enable the module

With the configuration complete and Launch property provisioned, you can enable the module.

1.	Click the **Module Configuration** tab.

2.	For **Module Enabled**, select “Yes”.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/module1.png)

3.	For **Launch Script URL**, enter the embed code `<script>` tag Launch provides that goes onto your site. When you create an environment and attach an adapter, the environment provides this `<script>` tag for you to put on your pages.

4.	Click **Save Config**.

5.	Refresh Magento cache. This can be done via Magento Admin (**System** > **Cache Management**) or [CLI Commands](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-cache.html).
