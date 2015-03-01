##Objective

In this lesson, you will be setting up an experience targeted activity in Adobe Target Standard. 

Our goal is to setup an activity which will be used across several devices. To do this we will have to create specific audience definitions and target device specific experiences to them.

We will be setting up 4 different audiences and set up experiences to deliver specific to these.

* Users that purchased on mobile: Audience of users that already purchased something on mobile devices
* Native mobile application audience : Aruba, Mobile Native App
* Mobile device audience via browser : Aruba, Mobile Browser
* General audience (the rest of users which do not fall under any of the above groups) : Default content (Fiji content)

##Exercise 1: 

* Step 1: Create Activity

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img1.png)

* Step2: Enter Activity Name – ensure that you create it using the name : Adobe Summit Lab 2015 – User<USERNUMBER>

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img2.png)

_Create the MOST SPECIFIC audience first in the Experience Targeting activity. This is how the server will evaluates the audiences_

* Step 3: Choose most specific audience - Audience A (Purchased on mobile).  We will be using the pre created audience “Users that purchased from mobile”

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3.png)

* Step 4: Click add experience and enter the URL to your travel website in the activity URL

http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img4.png)

* Step 5: Add mobile mbox parameter to URL targeting to bypass Mobile SDK limitation for sending mboxURL, set the value to your labuser$USERNUMBER, for instance labuser17 (this is needed in order not to conflict with rest of activities)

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












