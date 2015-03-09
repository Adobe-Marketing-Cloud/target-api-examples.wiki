##Objective

In this lesson, you will be setting up an experience targeted activity in Adobe Target Standard. 

Our goal is to setup an activity which will be used across several devices. To do this we will use pre defined audience definitions targeting specific devices and create experiences for them.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img0.png)

##Exercise 1: 

* Step 1: Navigate to [https://adobesummit2015.marketing.adobe.com/content/mac/adobesummit2015/target/activities.html](https://adobesummit2015.marketing.adobe.com/content/mac/adobesummit2015/target/activities.html)

* Step 2: Create Activity

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img1.png)

Note: If you see a Load unsafe script dialog box, press "Done".

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img11.png)

* Step 3: Enter Activity Name – ensure that you create it using the name : Adobe Summit Lab 2015 – User<USERNUMBER>
for example : Adobe Summit Lab 2015 – User71

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img2.png)

* Step 4: In this step, we will be adding all the audiences to be used in our activity.

_Create the MOST SPECIFIC audience first in the Experience Targeting activity. The reason for this is because the Visitor will be evaluated in serial order of the experiences. So if the visitor qualifies for the first experience, then the next one will not be evaluated._

* Step 4a: Click "Add Audiences" button, and Choose most specific audience - Audience "A: Users that purchased on mobile". 

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3-1.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3.png)

* Step 4b: Click "Add Experience Targeting" button, and then "Add Audiences". Choose the next audience - Audience "B: Users Visiting thru mobile app".

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3a.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3b.png)

* Step 4c: Click "Add Experience Targeting" button, and then "Add Audiences". Choose the next audience - Audience "C: Users Visiting thru mobile web".

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3c.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3d.png)


* Step 4d: Click "Add Experience Targeting" button, and then "Add Audiences". Choose the next audience - Audience "All Visitors".

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3e.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3f.png)

Your activity should look like this with all the audiences added:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img3g.png)
 
Now lets create the experiences for each of our audiences.

* Step 5: Click add experience for the Audience "A: Users that purchased on mobile". Enter the URL to your travel website in the activity URL

`http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html`

for example : 
http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser71.html

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img4.png)

* Step 6: Since the current Target Activity uses URL targeting by default, we need a way to enter the Activity from the mobile app. To do this, we will bypass the URL targeting by using a mbox parameter to indicate a mobile app.

* Step 6a) Click on the Globe icon to edit the targeting condition for Activity entry

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img41.png)

* Step 6b) Add mobile mbox parameter to URL targeting as shown below. Set the value to your labuser<USERNUMBER>, for instance labuser17.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img5.png)

* Step 7: Create the experience in the Visual experience composer. Select premiumReleaseLeft mbox and swap offer to Cancun offer from Release offers content folder. The release offers folder has already been populated with several offers.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img6.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img7.png)

Experience A will look like this

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img8.png)

* Step 8: Now lets create the experience for audience "B: Users Visiting thru mobile app". Click on "Experience B" to bring up the Visual Experience Composer.

Select premiumReleaseLeft mbox and swap offer to "Aruba, Mobile Native App" offer from Release offers content folder, as shown in these images. 

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img9a.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img9aa.png)

Experience B should look like this:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img9b.png)

* Step 9: Now, lets create the Experience C. Click on "Experience C" to bring up the Visual Experience Composer.
Click on the "premiumReleaseLeft" mbox and swap the offer to "Aruba, Mobile Browser" offer, as shown in these images. 

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10a.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10b.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10c.png)

Once completed, Experience C will look like this:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10c1.png)

* Step 10: Now, create the experience for audience "All Visitors" for default experience. Lets not make any changes for the default experience, just click on the Blue button to Save the experience in the Visual Experience Composer.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img10e.png)

The end activity diagram result should look the following way:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img12.png)

* Step 11: Add Conversion to Metrics as a click from any display mbox.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img13.png)

* Step 12: Save and close the activity without any changes to Settings tab. 

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img14.png)

* Step 13: Click on the blue Activate button

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img14a.png)

* Step 14: Fire up the browser and go to your travel website. You should see the experience D corresponding to the “All Visitors” audience showing the "Fiji" offer which is the default experience.

`http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html`

for example : 
http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser71.html

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson3_img15.png)

##Conclusion

In this lesson we learnt how to create an Experience Targeted Activity that can be used to target the same visitor across devices. 










