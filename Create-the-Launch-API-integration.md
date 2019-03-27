Integrating with Launch API provides API access to the Adobe Experience Platform Connector to deploy Adobe products. This process includes:

* Create the integration
* Collect data and configure JWT for Magento integration

## Create the Integration

1.	Log into your account at [Adobe I/O Console](https://console.adobe.io/).

2.	From the Adobe Developer Console, click **View Integrations**.

3.	From the drop-down menu, select your organization to add the integration and verify your role as System Administrator. This role is required to continue.

    ![Select User](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/io-user.png)

4.	Click **New Integration**.

5.	Select **Access an API**, then click **Continue**. This enables REST API access in this integration.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration1.png)

6.	Select the **Experience Platform Launch API service**, then click **Continue**.

    ![Launch Services](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration2.png)

7.	For the new integration, enter a **Name** and **Description**.
Use a descriptive name. Over time, you may have multiple integrations.

    ![Enter Name and Description](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration3.png)

8.	In the **Public keys certificate**s, drag and drop or click **Select a File** to add the public `.crt` file. For this example, you add the `reactor_public.crt` file. The file is displayed in a list.

    ![Add Keys](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration4.png)

9.	Select **Admin** as the role.

    ![Select Role](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration5.png)

10.	Select the proper **Product Profile**.

    ![Select Profile](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration6.png)

11.	Click **Create Integration**.

**Success!** You should see a creation message with links for additional information and an option to continue to integration details.

Click **Continue to integrations details** and continue to the next section.

![Integration Success](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration-success.png)

## Add Adobe services

To add your Adobe Analytics or Adobe Target to your Integration:

1. Click the **Services** tab.

2. Locate the Experience Cloud section and select **Adobe Analytics** or **Adobe Target**.

3. Select one or more profiles to give that group access to the service's features.

4. Click **Add Service**. Repeat as needed.

    ![Add Adobe Analytics](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/add-analytics.png)

    ![Add Adobe Target](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/add-target.png)

Added services display at the top of the Services tab.

![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/add-services.png)

To edit profiles or remove a service, hover over and select options.

![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/edit-services.png)

## Collect data and configure JWT for Magento integration

Next, you need to collect information and configure a JWT through the Integration details page. Keep these pages open to copy information for the Magento configuration, or use a test editor to copy and paste all information.

These instructions use the private key created previously. This token is required for configuring the Adobe Experience Platform Connector.

**Expiration Security**: For security, the JWT expires after 24 hours. Make sure to complete the configuration before the time limit expires. Or you will need to generate a new JWT.

1.	After creating the Integration, you should have the integration details open. If not, open the Integration from the Integrations list.

2.	(Optional) In the Overview tab, copy the following information and save it to a text file. Make note of the values.

    * Organization ID
    * API Key (Client ID)
    * Client secret (**Click Retrieve Client Secret** to see the value.)

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/overview.png)

3.	Click the **JWT** tab.

4.	In a file browser, open the private key file created previously in a text editor. Copy the entire contents of the file, including the Begin and End private key messages.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/private-key.png)

5.	Paste the copied key in **Paste private key**.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration7.png)

6.	Click **Generate JWT**.

7.	Scroll down the page to find the generated JWT. Copy the JWT and paste it in the text file. Make note of the value.

    **Important**: Do not close the page or click on another tab. We recommend keeping this page open or copy and pasting the content to a text editor to use when you create the Launch property.

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/integration8.png)

![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/info.png) Continue to the next section: [Configure the Adobe Experience Platform extension](https://github.com/magento/aep-launch/wiki/Configure-the-Adobe-Experience-Platform-extension)
