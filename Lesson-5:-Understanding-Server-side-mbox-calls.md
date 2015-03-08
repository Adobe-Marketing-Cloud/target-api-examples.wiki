##Objective

Adobe Target allows mbox calls to originate from a browser, mobile device or even another Server. 
The "Server Side delivery api" can be used to integrate Adobe Target with any non traditional testing and targeting activity.
For reference please review [https://marketing.adobe.com/developer/documentation/test-target/serverside-delivery](https://marketing.adobe.com/developer/documentation/test-target/serverside-delivery)

In this lesson we will learn how to use the server side delivery api to look at the content of our Lab activity.

##Exercise 1: Running Server side delivery api

For our activity we will simulate a server side POST request to the following url:

```bash
 http://adobesummit2015.tt.omtrdc.net/rest/v1/mbox/315335429-836?client=adobesummit2015
```

The request url contains a session id and the client code, the rest of the details are passed in the HTTP POST payload as shown below.

```json
{
  "mbox" : "premiumReleaseLeft",  
  "thirdPartyId" : "131270786211",  
  "requestLocation" : {
    "pageURL" : "http://adobe-marketing-cloud.github.io/adobesummit2015/labuser17.html",  
    "impressionId" : "1",
    "host" : "adobe-marketing-cloud.github.io"
  },
  "mboxParameters" : {
    "nativeMobileApp" : "labuser17"
  }
}
```

The request here does not contain mboxPC because we are relying on mbox3rdPartyId for tracking same user across channels. Usually the users are registered/logged-in in native application and from email/other IDs we can get the appropriate mbox3rdPartyId. 

In this case we just copied the third party id from web page in order to mimic real authentication in native application. The output belongs to audience B - Aruba offer.

* Step 1: Open up the PostMan plugin in Chrome browser

* Step 2: Locate the call titled **“04. Server side native app call via thirdPartyId”** and run it

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson5_img1.png)

* Step 3: Make a server side call to simulate a purchase. This will be achieved by sending custom profile attributes "purchaseOnMobile" via mbox call in a server side call. As result user will qualify for audience A (Users that purchased from mobile) - Cancun offer.

Locate the call titled **“05. Server side mbox call that add profile attributes”** and run it

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson5_img2.png)

_**Note**: Now your visitor profile referred to by your thirdparty id has recorded a purchase from the Mobile app – so you should see the corresponding experience when we refresh your browser using the same third party id._

* Step 4: Inspect your profile to see if the mobile app update has registered, for this you will use the Profile Fetch Api call.
Locate the call titled “06. View profile by thirdPartyId” in Postman and run it

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson5_img3.png)

* Step 5: Refresh your browser now to see the new experience that is shown for visitors after mobile app purchase.