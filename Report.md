# Inflation-IRL report

## Technical README

Our project was developed using android studio. It was tested both on the simulators and physical devices. 
All the used and needed libraries are mentioned in the next block. 


## The concept story

As we all know, inflation has been brutal this year in Estonia. More people are focusing on saving money on groceries. Sometimes it is hard to notice the price’s change so we are creating the opportunity to check the price history of the items in the grocery store. 
Our app will help Estonias look up the prices changes in grocery stores and will help to make a decision about what to buy. App will help buying the products whose prices have not been raised because of inflation. With our application you can scan the product barcode you will get the available price history of the product. 

## Brief report about project experience




### Which functional feature blocks does the project fulfil?

Our project uses:

* Persistent Storage - Cloud storage (Firestore DB)
* Camera API
* Integrating with Web service(parsing)
* Location-awareness


### What other technologies, libraries you used in your project.

androidx.appcompat:appcompat:1.5.1

com.google.mlkit:barcode-scanning:17.0.3

androidx.constraintlayout:constraintlayout:2.1.4

androidx.core:core-ktx:1.9.0

androidx.test.espresso:espresso-core:3.5.0

com.google.firebase:firebase-bom:28.0.1

com.google.firebase:firebase-firestore-ktx

com.google.firebase:firebase-storage-ktx

com.koushikdutta.ion:ion:3.1.0

org.jsoup:jsoup:1.14.3

androidx.test.ext:junit:1.1.4

junit:junit:4.13.2

com.google.android.material:material:1.7.0

com.google.android.material:material:1.7.0

androidx.navigation:navigation-compose:2.5.3

androidx.navigation:navigation-dynamic-features-fragment:2.5.3

androidx.navigation:navigation-fragment-ktx:2.5.3

androidx.navigation:navigation-fragment:2.5.3

androidx.navigation:navigation-testing:2.5.3


androidx.navigation:navigation-ui-ktx:2.5.3

androidx.navigation:navigation-ui:2.5.3

com.google.android.libraries.places:places:2.7.0


### Who worked on what? What went well? What went south?

* Karl Erik 
* Kaspar 
* Karl-Martin focused on the data parsing, added Firestore DB to the project and developed the wiki page.
* Kristen 

### What would you add/do if you had more time?

We would definitely add more stores in app options. It was quite difficult to get all the data from websites. Most of the e-shops do not use barcode search option thus making it difficult to get price info about the product. As well, parsing it is much more difficult for dynamic websites. 

### What was the most challenging problem?

Definitely trying to get info from the dynamic websites. This we did not manage for the prototype because of the time issues.  


## OWASP report


### MSTG-PLATFORM-1   -   The app only requests the minimum set of permissions necessary.

Link to github: [Test case](https://github.com/OWASP/owasp-mastg/blob/master/Document/0x05h-Testing-Platform-Interaction.md#testing-app-permissions-mstg-platform-1)

When testing app permissions the goal is to try and reduce the amount of permissions used by your app to the absolute minimum. While going through each permission, remember that it is best practice first to try and evaluate whether your app needs to use this permission because many functionalities such as taking a photo can be done without, limiting the amount of access to sensitive data. If permissions are required you will then make sure that the request/response to access the permission is handled handled correctly.

In our project there is location and camera usage. It is necessary that these 2 functionalities are not on all the time and only while using the app. 

After looking over the code, it can be said that all the permissions are handled according to the requirements. As well, when testing the application, the permissions are only asked when needed. 




***

### MSTG-CODE-5   -   Checking for Weaknesses in Third Party Libraries 

Link to github: [Test case](https://github.com/OWASP/owasp-mastg/blob/master/Document/0x05i-Testing-Code-Quality-and-Build-Settings.md#checking-for-weaknesses-in-third-party-libraries-mstg-code-5)

Android apps often make use of third party libraries. These third party libraries accelerate development as the developer has to write less code in order to solve a problem.

As well, we wanted to make use of the libraries to make our work faster and easier. 

For testing we followed the instructions on the provided gitHub page. After getting it to work, we got the following result:


[![Screenshot-2022-12-18-at-17-31-49.png](https://i.postimg.cc/wvvYrQQM/Screenshot-2022-12-18-at-17-31-49.png)](https://postimg.cc/Y4JPGgVB)

Overall majority of the dependencies passed. Only 8 of them had some issues. Out of these 5 have been reported with high severity. 

Most of these need to be fixed if we want to deploy the application because the older versions can lead to security vulnerabilities. As well, not all the used dependencies have safe versions available. These libraries have to be replaced and definitely need further investigation if deployment is in the mind. 
 
									