##Objective

In this lesson we will see how we can make the same call to the activity from a server side mbox api, which can be used from any server side application. We will make a call using the PostMan plugin, but can be done from any application.

_**Note**: The call here does not contain pcId (tntId) because that is not know on the device. We are relying on mbox3rdPartyId for tracking same user across channels. Usually the users are registered/logged-in in native application and from email/other IDs we can get the appropriate mbox3rdPartyId. In this case we just copied the third party id from web page in order to mimic real authentication in native application. The output belongs to audience B - Aruba offer._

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
