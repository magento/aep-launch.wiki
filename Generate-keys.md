Before opening Adobe I/O to begin integrations, generate a public/private key pair.

The Adobe Experience Platform Connector uses APIs to deploy a data layer, Adobe Analytics, and Adobe Target. Launch, Adobe’s SDK, and tag management system provide these APIs.

In order for the Adobe Experience Platform Connector to leverage the APIs in Launch, you must first get access to these APIs. Generate keys to later enter in your account through the Adobe I/O console to receive API access.

In order to create a JSON Web Token (JWT), you need to generate a public/private key. This guide uses self-signed keys. You may also purchase key pairs.

**Recommendation:** Adobe recommends naming your keys for easy reference and storing them in a folder. If you create multiple integrations, you can easily identify and manage which keys go with which integration. For these examples, we use `reactor_private.key` and `reactor_public.crt`.

## Create keys for Mac

These instructions provide commands for Mac OS.

1.	In your terminal, issue the following three commands to create a directory and generate keys:

          $ mkdir keys

          $ cd keys

          $ openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout reactor_private.key -out reactor_public.crt

2.	[Openssl](https://www.openssl.org/) requests specific information to incorporate into the keys. Enter the following:

    *	**Country Name**: This is a two-letter country code. For example: US
    *	**State or Province Name**: For example: California
    *	**Locality Name**: This might be the city. For example: Santa Monica
    *	**Organization Name**: Typically the company. For example: Grunions Incorporated
    *	**Organizational Unit Name**: Typically the section or department. For example: Engineering
    *	**Common Name**: Typically the server FQDN or your name. For example: Jane Doe
    *	**Email Address**:  For example:  `jane.doe@grunions.co`m

3.	After you input your information, open the current keys directory. You should see your `.key` and `.crt` files, with the name you used in the openssl command above.

## Create keys for Windows

These instructions provides commands for Windows using an Openssl client.

1.	Download an openssl client to generate public certificates. For example, see [Openssl windows client](https://bintray.com/vszakats/generic/download_file?file_path=openssl-1.1.1-win64-mingw.zip).
2.	Extract the folder and copy it to `C:/libs/`.
3.	Open a command line prompt and run the following commands:

          $ set OPENSSL_CONF=C:/libs/openssl-1.1.1-win64-mingw/openssl.cnf

          $ cd C:/libs/openssl-1.1.1-win64-mingw/

          $ openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout private.key -out certificate_pub.crt

4.	[Openssl](https://www.openssl.org/) requests specific information to incorporate into the keys. Enter the following:

    *	**Country Name**: This is a two-letter country code. For example: US
    *	**State or Province Name**: For example: California
    *	**Locality Name**: This might be the city. For example: Santa Monica
    *	**Organization Name**: Typically the company. For example: Grunions Incorporated
    *	**Organizational Unit Name**: Typically the section or department. For example: Engineering
    *	**Common Name**: Typically the server FQDN or your name. For example: Jane Doe
    *	**Email Address**:  For example:  `jane.doe@grunions.com`

    ![](https://raw.githubusercontent.com/wiki/magento/aep-launch/images/windows.png)
    :----:
    *Key generation on Windows*

    Keep track of where the public/private keys are. These will be used in subsequent steps.

5.	Navigate to the openssel folder you copied to `C:\libs`. You should see your `.key` and `.crt` files, with the name you used in the openssl command above.
