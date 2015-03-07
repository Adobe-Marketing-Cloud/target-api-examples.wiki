##Objective:

In this lesson you will verify that the correct experience is being delivered for a Mobile Web visitor, in addition we will introduce you to the Adobe Mobile SDK and create a simple app to verify the Mobile App experience.

##Exercise 1: Verify mobile web experience in a Mobile browser 

* Step 1 : Verify this either by visiting the following URL in your mobile browser (A), by running the Android Device Emulator (B). 

* Case A: In your mobile browser visit the following url:
`http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html`

like http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser71.html

* Case B: To use the Device Emulator, follow these steps

* Step B1: Open the Android Sdk, and open the project for <HOME>/target-api-examples/android-sdk

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img0.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img01.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img02.png)

* Step B2: Start the Browser Simulator by clicking on the green "Play" button and browse to your website:

`http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser<USERNUMBER>.html`

like http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/labuser71.html

* Step B3: Verify that you are seeing the Mobile Web Experience.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img1.png)

* Step 2: Use curl from a terminal window to simulate the call from mobile browser by passing in a user agent.

**API: standard mbox call that simulates mobile web browser**

`curl 'http://adobesummit2015.tt.omtrdc.net/m2/adobesummit2015/mbox/standard?mboxHost=adobe-marketing-cloud.github.io&mboxSession=1423399504966-9534&mbox3rdPartyId=-13127078621&mbox=premiumReleaseLeft&mboxURL=http%3A%2F%2Fadobe-marketing-cloud.github.io%2Ftarget-api-examples%2Ftravel-demo%2Flabuser71.html&mboxVersion=55' -H 'User-Agent: Mozilla/5.0 (Linux; U; Android 4.0.3; ko-kr; LG-L160L Build/IML74K) AppleWebkit/534.30 (KHTML, like Gecko) Version/4.0 Mobile Safari/534.30'`

* Step 5: Verify that the response contains the content for “Mobile Browser Audience ( Audience C )

**Response containing audience B - Aruba, Mobile Browser offer:**

`var mboxCurrent=mboxFactories.get('default').get('premiumReleaseLeft',-1);mboxCurrent.setEventTime('include.start');document.write('<div style="visibility: hidden; display: none" id="mboxImported-default-premiumReleaseLeft">');document.write('<!-- Offer Id: 8487  --><!-- \n{\n\t\"imageUrl\": \"images\/aruba-mobile-browser.jpg\",\n\t\"offerName\": \"Aruba, Mobile Browser\",\n\t\"offerContent\": \"We travel not to escape life, but for life not to escape us. This release is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue.\"\n}\n-->\n<section>\n<a href=\"#\" class=\"image featured\"><img src=\"images\/aruba-mobile-browser.jpg\" alt=\"\" \/><\/a>\n<header>\n\t<h3>Aruba, Mobile Browser<\/h3>\n<\/header>\n<p>We travel not to escape life, but for life not to escape us. This <a href=\"https:\/\/www.adobe.com\/solutions\/testing-targeting.html#\">release<\/a> is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue.\t\t\t\t\t\t\t\n<\/section>');document.write('</div>');mboxCurrent.setEventTime('include.end');mboxFactories.get('default').get('premiumReleaseLeft',-1).loaded();mboxFactories.get('default').getPCId().forceId("1423399504966-9534.28_19");`

##Conclusion

In this exercise you verified that the mobile web targeting works.

##Exercise 3: Build native mobile app experience in Android studio

Now lets create that native mobile app experience

* Step 3: Inspect the Native mobile app offer

In Target Standard, click on “Content” menu – and search for “Native mobile application” offer

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img2.png)

Edit the “Aruba, Mobile Native App” offer to inspect it

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img3.png)

_Note: The reason we have also added the HTML content is to be able to visualize the offer in Target Standard. The HTML content is ignored, only the JSON payload is used in mobile native app._

Contents of Native mobile app offer

`<!-- `
`{`
	`"imageUrl": "images/aruba-mobile-native.jpg",`
	`"offerName": "Aruba, Mobile Native App",`
	`"offerContent": "We travel not to escape life, but for life not to escape us. This release is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue."`
`}`
`-->`
`<section>`

`<a href="#" class="image featured"><img src="images/aruba-mobile-native.jpg" alt="" /></a>`
`<header>`
	`<h3>Aruba, Mobile Native App</h3>`
`</header>`
`<p>We travel not to escape life, but for life not to escape us. This <a href="https://www.adobe.com/solutions/testing-targeting.html#">release</a> is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue.							`
`</section>`

* Step 4: Fire up the Android Studio and open the example project located in the folder:
<HOME>/target-api-examples/android-sdk

* Step 5: Update the app.properties in the <PROJECT>/app/assets folder to use your lab user name. This will be passed as a parameter to the mbox calls.

`mbox=premiumReleaseLeft`
`url=http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/`
`nativeAppMboxParameter=nativeMobileApp`
`nativeAppMboxParameterValue=labuser<USERNUMBER>`
`purchaseProfileParameter=profile.purchaseOnMobile`

* Step 6: Open the TargetExperience.java file. Edit the fetchAndSetExperience method to look like this

```java 
    private void fetchAndSetExperience(Properties appProperties,
                                   Map<String, Object> additionalParameters) {
    Target.clearCookies();
    final String url = appProperties.getProperty("url");
    String mbox = appProperties.getProperty("mbox");
    String nativeAppMboxParameter = appProperties.getProperty("nativeAppMboxParameter");
    Map<String, Object> parameters = new HashMap<>();
    parameters.put(nativeAppMboxParameter, "true");
    parameters.put("mbox3rdPartyId", getMbox3rdPartyId());
    for (Map.Entry<String, Object> parameterEntry : additionalParameters.entrySet()) {
        parameters.put(parameterEntry.getKey(), parameterEntry.getValue());
    }
    TargetLocationRequest locationRequest = Target.createRequest(mbox, url, parameters);
    final TargetExperience targetExperience = this;
    Target.loadRequest(locationRequest, new Target.TargetCallback<String>() {
        @Override
        public void call(final String content) {
            targetExperience.runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    MobilePayload mobilePayload = getMobilePayload(content);
                    new DownloadImageTask(experienceImage).execute(url + mobilePayload.getImageUrl());
                    offerName.setText(mobilePayload.getOfferName());
                    offerContent.setText(mobilePayload.getOfferContent());
                }
            });
        }
    });
}`

* Step 4: Now hit the Green Play button to compile and run the emulator

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img4.png)

* Step 5: In Android simulator login via mobile app (Android Summit) in order to receive your mbox3rdPartyId and then receive mobile app targeted experience on next screen

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img5.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img6.png)

* Step 7 : Press on "Buy now" button in mobile app and visualize the audience A experience - Cancun offer:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img7.png)
