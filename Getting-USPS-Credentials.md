To use the USPS shipping module, you will need a _store-specific_ set of `USERNAME` and `PASSWORD` credentials.

## Register at the USPS Web Tools API Portal

Start by navigating to https://www.usps.com/business/web-tools-apis/welcome.htm

![image](https://github.com/lat9/usps/assets/2685585/ce3c7aa1-e91f-45d1-832a-492aca770e27)

... and clicking the _**Register Now**_ button to see the "Registration for USPS Web Tools" form:

![image](https://github.com/lat9/usps/assets/2685585/919c4b3f-472e-4d1a-b303-8c8f352f467e)

Fill the above form out and click the _**Submit**_ button.  You'll see a confirmation message that looks similar to the following:

![registration-confirmation](https://github.com/lat9/usps/assets/2685585/c964182f-6d16-4919-8706-fba4c0eeba65)

## Receive the Registration Email

Shortly after you submit the registration form, you'll receive an email from `registration@shippingapis.com` that contains the `USERNAME` and `PASSWORD` values that you need to configure the USPS shipping module:
```
***** Please DO NOT REPLY to this automated message. Contact information is provided below. *****

Thank you for registering for the U. S. Postal Service's Web Tools Application Programming Interfaces (APIs).  Your credentials can be found below. If you are using third-party software, refer to your software provider for further instructions to begin using Web Tools with your application. Keep this email for your records and proceed to the next steps to complete integration.

For Company:  <the company name you entered> Your Username is xxxxxxx Your Password is xxxxxxxx

Next Steps:

I. Request API Permissions
API access and permissions are added separately after registration. To obtain these permissions, contact [webtools@usps.gov](mailto:webtools@usps.gov). 

Provide in your request for access:
-	Username/UserID (from the automated registration email): 
-	USPS Mailer ID (MID):
-	Company Website:
-	Are you a shipper or software provider? Please provide details on how your business will use the APIs. 
-	List of API(s) to which you would like access and expected volume (peak daily, weekly, monthly) – reference [www.usps.com/webtools](http://www.usps.com/webtools) for a complete list of APIs
```

You're registering as a 'shipper' and the APIs used by the USPS shipping module are `RateV4` and `IntlV2`.