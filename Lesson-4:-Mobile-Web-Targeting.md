##Objective:

In this lesson you will create a simple mobile web application that will show experience targeting is working across devices

##Exercise 1:
Set up mobile app code project in the Android Studio using the Adobe mobile sdk:
(https://github.com/Adobe-Marketing-Cloud/mobile-services/tree/master/sdks/Android/AdobeMobileLibrary)

* Step 1: Open up Terminal

* Step 2: Browser to ~/.

* Step 3: Clone the Adobe Summit project

git clone https://github.com/scoroi/adobesummit2015.git

* Step 4: Open Android Studio, and import the project from the local folder retrieved from github

* Step 5: Start the Browser Simulator and browse to your website:

http://scoroi.github.io/adobesummit2015/labuser<USERNUMBER>.html.

* Step 6: Verify that you are seeing the Mobile Web Experience.

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img1.jpg)

##Exercise 2: Understand mobile app targeting

In this exercise you will be validating native mobile app targeting by looking at the actual mbox request

* Step 1: Verify Mobile App targeting by issuing a mbox call that simulates Native Mobile App user agent

Open up Terminal, copy the curl command from box below:

_NOTE: This particular call has been made via curl because Chrome browser add-on cannot change "User-Agent" HTTP header. In this call we are simulating a iphone app by passing in the user agent for iPhone 5._

**API: standard mbox call that simulates mobile app**

`curl 'http://adobesummit2015.tt.omtrdc.net/m2/adobesummit2015/mbox/standard?mboxHost=scoroi.github.io&mboxSession=1423399504966-9534&mbox3rdPartyId=-13127078621&mbox=premiumReleaseLeft&mboxURL=http%3A%2F%2Fscoroi.github.io%2Fadobesummit2015%2Flabuser17.html&mboxVersion=55' -H 'User-Agent: Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A334 Safari/7534.48.3'`

* Step 2: Verify that the response contains the content for “Mobile Browser Audience ( Audience C )

**Response containing audience B - Aruba, Mobile Browser offer:**


`var mboxCurrent=mboxFactories.get('default').get('premiumReleaseLeft',-1);mboxCurrent.setEventTime('include.start');document.write('<div style="visibility: hidden; display: none" id="mboxImported-default-premiumReleaseLeft">');document.write('<div id=\"mboxClick-premiumReleaseLeft\" onclick=\"mboxFactories.get(\'default\').getSignaler().signal(\'click\', \'premiumReleaseLeft-clicked\', \'mboxTarget=4362.1541\')\">');document.write('<!-- Offer Id: 8064  --><!-- \n\t\t\t\t\t\t\t    \t{\n\t\t\t\t\t\t\t    \t\t\"imageUrl\": \"images\/cancun.jpg\",\n\t\t\t\t\t\t\t\t\t\t\"offerName\": \"Cancun like never before (Purchase on mobile)\",\n\t\t\t\t\t\t\t\t\t\t\"offerContent\": \"We travel not to escape life, but for life not to escape us. This release is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue.\"\n\t\t\t\t\t\t\t    \t}\n\t\t\t\t\t\t\t     -->\n<section>\n\t\t\t\t\t\t\t\t\t<a href=\"#\" class=\"image featured\"><img src=\"images\/cancun.jpg\" alt=\"\" \/><\/a>\n\t\t\t\t\t\t\t\t\t<header>\n\t\t\t\t\t\t\t\t\t\t<h3>Cancun like never before (Purchase on mobile)<\/h3>\n\t\t\t\t\t\t\t\t\t<\/header>\n\t\t\t\t\t\t\t\t\t<p>We travel not to escape life, but for life not to escape us. This <a href=\"https:\/\/www.adobe.com\/solutions\/testing-targeting.html#\">release<\/a> is all about features and productivity. Target makes it easy for you to create personalized digital experiences that deliver real results and revenue.\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t<\/section>');document.write('<\/div>');document.write('</div>');mboxCurrent.setEventTime('include.end');mboxFactories.get('default').get('premiumReleaseLeft',-1).loaded();mboxFactories.get('default').getPCId().forceId("1214325.21_19");`

++ Conclusion

In this exercise you verified that the mobile native app targeting works by issing a command to the edge server simulating an actual native mobile app

++ Exercise 3: Build native mobile app experience in Android studio

Now lets create that native mobile app experience

+ Step 1: Inspect the Native mobile app offer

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

* Step 2: Fire up the Android Studio and open the TargetExperience.java file.

* Step 3: Edit the fetchAndSetExperience method to look like this

`private void fetchAndSetExperience(Properties appProperties,`
                                   `Map<String, Object> additionalParameters) {`
    `Target.clearCookies();`
    `final String url = appProperties.getProperty("url");`
    `String mbox = appProperties.getProperty("mbox");`
    `String nativeAppMboxParameter = appProperties.getProperty("nativeAppMboxParameter");`
    `Map<String, Object> parameters = new HashMap<>();`
    `parameters.put(nativeAppMboxParameter, "true");`
    `parameters.put("mbox3rdPartyId", getMbox3rdPartyId());`
    `for (Map.Entry<String, Object> parameterEntry : additionalParameters.entrySet()) {`
        `parameters.put(parameterEntry.getKey(), parameterEntry.getValue());`
    `}`
    `TargetLocationRequest locationRequest = Target.createRequest(mbox, url, parameters);`
    `final TargetExperience targetExperience = this;`
    `Target.loadRequest(locationRequest, new Target.TargetCallback<String>() {`
        `@Override`
        `public void call(final String content) {`
            `targetExperience.runOnUiThread(new Runnable() {`
                `@Override`
                `public void run() {`
                    `MobilePayload mobilePayload = getMobilePayload(content);`
                    `new DownloadImageTask(experienceImage).execute(url + mobilePayload.getImageUrl());`
                    `offerName.setText(mobilePayload.getOfferName());`
                    `offerContent.setText(mobilePayload.getOfferContent());`
                `}`
            `});`
        `}`
    `});`
`}`

* Step 4: Start the Android Studio and open the AdobeSummit project

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img4.png)

* Step 5: In Android simulator login via mobile app (Android Summit) in order to receive your mbox3rdPartyId and then receive mobile app targeted experience on next screen

_Hint: In order to easily complete text input via command line into simulator use adb binary from Android Sdk platform tools: _

`_adb shell input text 'labuser17@adobesummit.com'_`

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img5.png)

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img6.png)

* Step 7 : Press on "Buy now" button in mobile app and visualize the audience A experience - Cancun offer:

![](http://adobe-marketing-cloud.github.io/target-api-examples/travel-demo/lab-images/lesson4_img7.png)
