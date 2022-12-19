# Inflation-IRL report

## Technical README

This is an Android app made as a part of Mobile Application Development course. The app is written in Kotlin and built using Gradle. 

Video link: [https://drive.google.com/file/d/1RhqHx-LwBboNke0LQmTVEa75Yx1zjBTZ/view?usp=share_link](https://drive.google.com/file/d/1RhqHx-LwBboNke0LQmTVEa75Yx1zjBTZ/view?usp=share_link](https://github.com/karl-martin-karno/Inflation-IRL/wiki/Report)

An app that gives information about historic grocery store prices can provide useful information for individuals, businesses, and policymakers by allowing them to monitor changes in the cost of living and the prices of specific grocery items. This can help people make informed decisions about their budgets and consumption patterns, and it can also provide insights into economic trends and conditions.

## Prerequisites

In order to build and run this app, you will need to have the following software installed on your development machine:

* Android Studio
* The Android SDK (included with Android Studio)
* A device or emulator running Android 9 (Pie) or higher

## Building the app

To build the app, follow these steps:

1. Open Android Studio and select "Open an existing Android Studio project" from the welcome screen.
2. Navigate to the root directory of the project and select the build.gradle file in the root directory.
3. Wait for the project to build and the necessary dependencies to be downloaded.
4. Once the build is complete, you can run the app by clicking the "Run" button in the toolbar or by using the Shift+F10 shortcut.

## Dependencies

Dependencies are specified in the build.gradle file and are automatically downloaded by Gradle when the project is built.


***


Our project was developed using android studio. It was tested both on the simulators and physical devices. 

* Run the sample code on your Android device or emulator. 


## The concept story

As we all know, inflation has been brutal this year in Estonia. More people are focusing on saving money on groceries. To give a better overview of the changing prices, we are providing the opportunity to check the price history of the items in the grocery store. 

Our app will help to look up the price changes in Estonian grocery stores and will help to make a decision about what to buy. Because users can compare current prices to historic ones, users can make a more educated decision on whether to buy something or not. With our application you can scan the product barcode, and get available price history in a neat form. 

A user can go to a shop and use their phone to scan in the barcode of a product. This makes a request to the store's API and saves the product's information (including price) at the current time. The user can then view the product's previous prices and decide whether they find the price difference too huge to support it by buying the product.

Each user-made scan provides a datapoint at a certain timestamp. This data is then saved to a database and can be used in the future as a datapoint for comparing prices. In a way, we are crowd-sourcing historic grocery store product information/prices.

## Brief report about project experience




### Which functional feature blocks does the project fulfil?

Our project uses:

* Persistent Storage - Cloud storage (Firestore DB)
* Camera API (For taking a picture of the barcode)
* Integrating with Web service (HTML parsing)
* Location-awareness (The store is chosen based on the location)


### What other technologies, libraries you used in your project.

Google Material UI BottomNavigationView together with navigation graph for consistent and predictable user experience 

Barcode Scanner from Google Machine Learning kit - detecting barcode from still images

JSoup and Ion for making http requests and parsing the html response

Firebase for data storage

Google Places API to get the store the user is located in.


### Who worked on what?

* Karl Erik - permissions checks, integrating the firebase database storage, attempting data parsing via Wayback machine, presentation
* Kaspar - integrating Google ML kit, prototyping in Figma, created the UI, added navigation
* Karl-Martin - focused on the data parsing, added Firestore DB to the project and developed the wiki page.
* Kristen - added getting the correct store based on gps location and some data parsing.

### What went well?

Although it wasn't initially planned like this, we ended up implementing features similar to what we have done in homeworks/projects. So, we got another chance to utilize the knowledge we learned throughout the course.

The project team learned valuable lessons and gained new skills during the course of the project. Now we are better aware of problems that can be addressed in future projects to improve the chances of success.

### What went south?
Google ML kit has an example project with quite a few examples. Ideally, we would have replaced our barcode scanning view with video object detection (identical to this https://i.imgur.com/vPzrCF4.gif) however implementing this proved to be much more challenging than expected. Example code from the Google ML project is written 2 years ago and the project dependencies clashed with ours and we couldn't find a way to make it work. So our only option was to create everything from scratch. If we had managed to add this it would have substantially improved the user experience of our application but for now we settled on a simpler solution.

It took us a long time to realise that grocery stores do not provide any good APIs for requesting product information. None of the bigger grocery stores do not return data in an easily parseable format like JSON, but they rather use templating systems that return HTML responses. This meant that when we initially planned to gather our price data by parsing JSON, we now had to parse HTML instead, which is a much more difficult task.

What is more, we wanted to use WaybackMachine for finding data points about historic prices for products. Since we parse HTML, then this means that our parser is totally dependent on the design of the webpage. We managed to create a parser to read in data from the current Prisma webpage, but when we try to parse a webpage from 2020, we cannot use the same HTML parser, as the webpage has changed. This means that parsing HTML for product info is not a viable nor sustainable solution, as the current design of stores might change in the future, thus causing our parsers to break as well.


### What would you add/do if you had more time?

We would definitely add more stores in app options. It was quite difficult to get all the data from websites. Most of the e-shops do not use barcode search option thus making it difficult to get price info about the product. Parsing the data was also much more difficult than we anticipated.

We would contact stores on whether they would be interested in providing a nicer API where we could get product information.

Add a search bar in the history view.

Would have started earlier.

### What was the most challenging problem?

Definitely trying to get info from the dynamic websites. We did not manage to implement this fully for the prototype, as we realised too late that the stores just don't provide a reliable API for this.  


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
 
									