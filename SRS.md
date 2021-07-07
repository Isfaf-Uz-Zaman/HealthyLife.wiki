


<h1>Software Requirements Specification<br/>For<br/> 
Healthy Lifestyle </h1> <br/><br/>

## Prepared by 

<br/><br/> 

### Isfaf Uz Zaman - 1811991042

### Md. Tansin Ullah Nabil - 1811868042

### Monika Rahman - 1821654642

### Gulam Sarwar - 1821700642

 


<br/><br/><br/>


North South University <br/>
Software Engineering (CSE - 327) <br/>
7 July 2021<br/>




## Chapter 1 
### Introduction 
"Health is wealth" - this quote becomes more meaningful and realizable to most people nowadays as we are going through the Covid-19 pandemic. Being healthy becomes the most wanted thing to have. Now, more people are trying to be healthy than ever. But, in a country like Bangladesh, it's hard to lead a healthy lifestyle. It's not an easy task for everyone to be on a healthy checklist, and sometimes it's pretty hassling to get a doctor's appointment in this situation where lockdown is going now and then. It will be pretty helpful for the people in need who want to have doctors' appointments, follow a proper diet chart, and get help in exercise.
### 1.1 Purpose 
The "Healthy Lifestyle app" is arranged in a way that people can easily use this App for their needs. Other purposes of this are given below:
* 	Any user can get a doctor's appointment quickly without any hassle or going outside.
* 	Users can order essential supplies just by sitting at home or any place.
* 	By using diet charts, users can maintain a healthy lifestyle.
* 	Users can use exercise records/videos by their choice.
* 	Easily can find different healthy cooking recipes.
* 	Users can utilize their phones for their daily exercises.
### 1.2 Intended Audience 
* 	Developers 
* 	Project Testers 
* 	Marketing Department 
* 	Health department


### 1.3 Intended Use 
* 	**Developers:** <br/> Developers can easily use this SRS to understand the project for which part they should focus more on which features they wanted to add or where they can improve or upgrade.  
* 	**Project Testers:** <br/> Project testers can use this SRS to test the software as per requirements. This will make the testing more organized as SRS testers can quickly understand where to look and what error or bug they should be looking for.
* 	**Marketing Department:** <br/> The marketing department can use this SRS to promote their business and how things can be beneficial for their customers or clients.
* 	**Health department:** <br/> The health department can use this SRS to focus on what they can provide to more people in real life.

### 1.4 Product Scope  

This Android application is for the people who have been less productive during the pandemic and became obese and want to improve their health by specialized doctors' diet charts. This is an entirely new application that we will build from scratch, which will contain some features and ease up the patient's diets routine to maintain a good healthy life.
<br/> **Benefits of this web application:**
 
1. Users can Call or contact any doctor they want.
2. Users can find specialized doctors.
3. Users can count their walking or running steps.
4. Users can set reminders for their diet routine or exercises.
5. Users can find specific diet charts.
6. Users can order Diet items from the store at home.
7. Users can find diet recipes according to their health.
8. Users can look for nearby gyms.
9. Users can have their account to login into the system.
10. Users can watch exercise videos to improve their health. 



**The objective of our mobile  application is to:** 
1. Make people understand how changing food habits can avoid future diseases.
2. Help those people who are suffering from overweight-related problems.
Goals: 
1. Our goal is to ensure everyone can live healthy without any help from medicine.
2. Every person can ensure a productive lifestyle.
3.As daily essentials will be available in the online store, it will save everyone's time.
1.5 Risk Definition 
1. For an unstable internet connection, users will face some problems finding the contact information of their specific doctors.
 2. For internet problems, users might not find their nearby gyms.
3. For unstable internet connection, users will face buffering during the exercise videos.
 
## Chapter 2
### Overall Description 
We will build an android based application that will be very useful for all types of people who want to maintain a healthy lifestyle. It would be more beneficial for those suffering from overweight-related problems like fatty liver, diabetes, or even blood pressure problems. To gain better health, the user won't have to consume any medicine. All they have to do is to follow this application to change their daily lifestyle. This is ultimately a new product, and we are going to build it from scratch. 




### 2.1 User Classes and Characteristics 
This android based application helps overweight patients or also those who want to live a healthy life without any medicine by changing their lifestyle. The user will get a proper diet plan, recipes, and proper guidelines from this application. This application is user-friendly, so anyone can use this application for an emergency if they need to talk to the doctor. 
*  The user can be an overweight person. 
*  The user can be a person who has diabetes. 
*  A user can be a person who needs a proper diet plan. 
*  Users can buy essentials online.
### 2.2 User Needs 
The users will be using this application for their daily style. Usually, people don't get any diet plan from doctors unless they get sick, like diabetics or blood pressure. This application will help avoid any future sickness and avoid any regular medicine in their life. If they need to buy the food items, they will buy them from the store in the application. The products will be delivered to the user's desired address. With the help of this application, the user can watch exercise videos that will motivate them to do the exercise correctly. The user can set their reminder and schedule their activity. If the user wants, they can have an online consultation with a doctor through live chat. 


### 2.3 Operating Environment 
The operating environment for the app Healthy Lifestyle is given below. 
*  Operating system: Any Android OS which supports android apps can run this App.
*  Database: Firebase.
*  Platform: JAVA, Android Studio, Firebase.


### 2.4 Constraints 
*  We have to develop the application in JAVA language with the help of Android studio. 
*  The developed system must work in the Android studio. 
*  We have to finish the project within 1 or 2 months. 

 

### 2.5 Assumptions 
*  Users can read and write in English. 
*  Users have devices that support Android Applications. 
*  Users have an internet connection. 
*  Users are familiar with operating and installing android apps.
*  Users have minimum Android version 4.0 or Up.
## Chapter 3 
### Requirements 
### 3.1 Functional Requirements 

**1.**	**As a user**
I want to talk to a specialized doctor 
so that I can take some advice.
#### Confirmation
*  Users can find their specialized doctors with categorized orders (ex. Medicine specialist, orthopedics specialist, neurologist, etc.).
*  Users can find their specific specialized doctors with names, addresses, and phone numbers.
*  If the user clicks on the phone number, then the system will open the phone dialer to call the doctor if the user needs it.
*  If the user clicks on the email, the system will open the email section to send an email to that specific doctor.

 
**2.** **As a user**
        I want to set a reminder
        so that I never forget my important task. 
#### Confirmation
* User has to go on the "Reminder" tab, located on the Home of the App.
*  	 User can set a reminder for their works.
*  	 User has to press the button to set the time and if it is a repeating reminder or not.
*  	 User can set a label to remember the time that it is reminding them.
*  	 Users can create or delete any reminder if they want.

**3.** **As a user**
I want a pedometer
so that I can count my steps.
#### Confirmation
*  User can find out how many calories they burn.
*  User can set a goal for how many steps he wants to walk.
*  User can reset the step counter as he thinks it's enough for that day.
*  After setting a goal, the Step counter will give him an alert message that his goal is successful if the user completes their goal.

**4. ** **As a user **
I want a diet chart so that I can follow daily guidelines.
*  User will provide personal details which will generate BMI index.
*  User will be able to change personal details and set a diet goal.
*  User will get a weekly diet chart based on the provided preferences.
*  User will know how many calories they are taking each day.
*  User will be notified when it's time for them to eat.
*  User will request a particular diet plan if they face any problem with the current plan.

**5. ** **As a user**
I want to buy the essential products from an online store 
so that I can get the right product easily 
#### Confirmation
*  User can search for an item from the store.
*  User can keep the product in the cart and confirm order later.
*  User can buy bundle packs based on the diet chart.
*  User will not be able to order more than the stock limit.
*  User can get cash on delivery or online payment.
*  User can cancel the order.
*  User can reorder based on their previous order.
*  Users can become premium members for special discounts.
*  User can use coupon codes for discounts.

**6.** **As a user**
I want to join a gym so that I can do exercise.
#### Confirmation
*  User will be able to see the gyms nearby through a map.
*  User can get the opening and closing details of their nearby gyms.
*  User can request reservations daily basis in his nearby gym.




   


**7.** **As a user**

         I want to have my account to get easily access
#### Confirmation
	* Users can find easily log in option on "Home page"
* 	User can simply his/her account by username and password.
* 	User can find her/his saved recipes in account
* 	User can find the diet chart 
* 	User can share his/her thoughts of his/her healthy journey.
* 	User have his/her privacy protected.




**8.** **As a user**
I want to save my recipes in my account
#### Confirmation
	* User easily can log in his/her account 
* 	User can see different types of recipes 
* 	User can save his/her choice of recipes just by clicking the “save” button.
* 	User can see his/her save recipes in the saved recipe option.


**9.** **As a user**
I want to have a doctor's appointment easily.
#### Confirmation
*       User can get a doctor's appointment easily by searching what kind of doctor he/she needed.
* 	User have to fill up some information to get appointment


**10.** **As a user**
I want to exercise by watching exercise videos
#### Confirmation
*       User can exercise by watching videos.
* 	User can find their specific exercise from the exercise videos tab.

### 3.2 Non Functional Requirements 
####Performance Requirements: 
* This App requires an android device.
* The Android version must be Android 4.0 or Up.
* Minimum 1GB of ram required for this application.
*  Response to any kind of interaction must take no longer than 3 seconds to appear on the screen. 
Security Requirements: 
• 1. System will use a secure database system. 
• 2. Normal users can just read or write information but they cannot edit or modify existing information without admin’s permission.





### Error Handling: 

*  This App can handle errors which throw some exceptions without any data loss.

### Safety Requirements: 
* System use must not cause any harm to humans.
* System will not steal any private datas.



