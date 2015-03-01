##Objective
In this lesson we will learn how to use profile api to inspect and update profiles without using mbox calls. We will then use the attributes that were updated offline in custom success metrics.

##Exercise 1: Using profile update api

The aim of this step is to show how to update user context profile using profile API. This step can serve as replacement for step 10 (Lesson 3) but has the benefit of the fact that activity state for particular user is not changed. It is a powerful feature to enrich user profile with data coming from other channels/sources such as in-retail POS etc

* Step 1: In PostMan, locate the method titled **"07. Update profile by thirdPartyId"** and run it

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson6_img1.png)

##Exercise 2: Setting up Audience in reporting in Target Standard 

* Step 1: Open up the Activity in Target Standard, edit the activity and go to the “Settings” step

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson6_img2.png)

* Step 2: Click on “+” button under Audiences for reporting

* Step 3: Choose the POS Presence reporting segment, and click Add to Reports.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson6_img3.png)

If you choose to inspect the POS Presence audience, you will see that it checks whether a POSpresence parameter is in the profile.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson6_img4.png)

You may also choose to add this audience targeting condition on the conversion step like this:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson6_img5.png)

##Conclusion

In this lesson you learnt how to update the profile using the profile update api and use that condition in an audience for targeting in a success metric or reporting audience.




