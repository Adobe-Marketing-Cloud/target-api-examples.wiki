##Objective

In this lesson, you will be setting up an experience targeted activity in Adobe Target Standard. 

Our goal is to setup an activity which will be used across several devices. To do this we will have to create specific audience definitions and target device specific experiences to them.

We will using 2 pre defined audiences in target standard and set up experiences to deliver specific to these.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img0.jpg)

##Exercise 1: 

* Step 1: Navigate to [https://adobesummit2015.marketing.adobe.com/content/mac/adobesummit2015/target/activities.html](https://adobesummit2015.marketing.adobe.com/content/mac/adobesummit2015/target/activities.html)

* Step 2: Create Activity

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img1.png)

Note: If you see a Load unsafe script dialog box, press "Done".

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img0.png)

* Step 3: Enter Activity Name – ensure that you create it using the name : Adobe Summit Lab 2015 – User<USERNUMBER>

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img2.png)

_Create the MOST SPECIFIC audience first in the Experience Targeting activity. This is how the server will evaluates the audiences_

* Step 4: Choose most specific audience - Audience A (Purchased on mobile).  We will be using the pre created audience “Users that purchased from mobile”

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3.png)

* Step 5: Click add experience and enter the URL to your travel website in the activity URL

`http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html`

for example : 
http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser71.html

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img4.png)

* Step 5: Since the current Target Activity uses URL targeting by default, we need a way to enter the Activity from the mobile app. To do this, we will bypass the URL targeting by using a mbox parameter to indicate a mobile app.

* Step 5a) Click on the Globe icon to edit the targeting condition for Activity entry

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img4-1.png)

* Step 5b) Add mobile mbox parameter to URL targeting as shown below. Set the value to your labuser<USERNUMBER>, for instance labuser17.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img5.png)

* Step 6: Create the experience in the Visual experience composer. Select premiumReleaseLeft mbox and swap offer to Cancun offer from Release offers content folder. The release offers folder has already been populated with several offers.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img6.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img7.png)

Experience A will look like this

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img8.png)

* Step 7: Create the experience for audience B (native mobile App) since it is second most specific experience. Choose the offer for Aruba

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img9.png)

* Step 8: Create the experience for audience C (mobile browser) and swap the offer for mbox premiumReleaseLeft to Aruba, Mobile Browser offer

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10.png)

* Step 9: By similar steps add All Visitors as the audience D which has the default experience. The end activity diagram result should look the following way:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img11.png)

* Step 10: Add Conversion to Metrics as a click from any display mbox

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img12.png)

* Step 11: Save and close the activity without any changes to Settings tab. After that activate the activity.

* Step 12: Fire up the browser and go to your travel website. You should see the experience D corresponding to the “All Visitors” audience.

##Conclusion

In this lesson we learnt how to create an Experience Targeted Activity that can be used to target the same visitor across devices.











