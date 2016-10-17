#1	Introduction
##1.1	Purpose of the system
Health Tracker is an application to track food consumption and activities. Based on this data it provides the users information about their performance in a given time interval.

##1.2	Core System Functionalities
•	The user must be able to provide profile information, such as:
_ Date of birth
_ Gender
_ Height
_ Weight
_ Notes: Goals, desired weight, nutrition, etc.

•	User must be able to update weight as they lose or gain weight. The various updates must be kept as a history. Other fields can be modified.

•	The user also must be able to add information about food consumed and energy expended. 

•	The food consumed must be entered using information from an external database (such as [1]). 

•	User must be able to search and find the type of food and enter the quantity so that the application can determine the nutritional value.

•	The application must calculate total expenditure if the user enter information about energy spent; type of activity and duration.

•	Based on the information provided, the system must compute information about the user's energy intake and output as well as the balance (in terms of calories). It must provide ideal requirements for the given profile for calories, gender, height). It must show information about the food in terms of its weight and percentage of recommended intake (based on published recommendations2). It must calculate BMI [2] according to

BMI = Mass(kg)/Height(m)^2

•	The system must also keep a list of foods that a person has had before (My Foods). The user must be able to search and browse these items and see their details.

•	Finally the system must show the trend of nutritional and energy output for a given interval.

##1.3	Definitions, Acronyms, and Abbreviations

Important terms and concepts are listed here. More will be added when it is needed.

**_Health Tracker_** The name of the application

**_Activity_** User’s physical actions that he/she performs for fitness

**_Model_**	A schematic description of a system that accounts for its known or inferred properties

**_BMI_** Body Mass Index [2]	

**_System_** Any action performed by the application is assumed to be performed by the system

**_GUI_** Graphical User Interface

**_Log_** Records of application’s all interactions.


## 1.4	References
[1] N. A. Library. Usda food composition databases {agricultural research service. https://ndb.nal.usda.gov/ndb/doc/, 2016. Accessed: 2016-09-20.

[2] Wikipedia. Body mass index | wikipedia, the free encyclopedia, 2016. [Online; accessed 21-September-2016].

#2 Current System
No system is in place but you can see the examples of “health tracking” applications on the internet.

# 3	Proposed System
## 3.1	Functional Requirements
### 3.1.1	The user
a)	Must be able to sign in to/out from the system.

b)	Must use a unique e-mail and a password to sign up. 

c)	Must use a username and the password to login to the system.

d)	Must be able to recover her password if she does not remember it by entering her e-mail. Password recovery instructions should be sent to her e-mail address.

e)	Must create a profile after signing up by entering the following information:

*	Name
*	Username
*	Date of birth
*	Gender 
*	Height
*	Weight
*	Notes

f)	Must be able to provide information about what she ate and the quantity.

g)	Must be able to update the following information:

*	Weight
*	Notes
*	Consumption data
*	Exercise/activity data

h)	Must be able to delete/deactivate her account.

i)	Must be able to see her BMI value.

j)	Shall be able to save set of exercises.

k)	Shall be able to save meals (list of food that she eats properly).

l)	Shall be able to search for food and display the nutritional values.

m)	Shall be able to search for past activities.

##3.1.2	The system
a)	Must compute the nutritional information based on the information provided by the user about what they ate and the quantity.

b)	 Shall be able to give the nutritional value in weigh (g, mg, IU, as specified), and % of daily recommended values for a specific value of calorie diet. (See https://www.dsld.nlm.nih.gov/dsld/dailyvalue.jsp for daily recommended values of nutrients.)

c)	Shall be able to compute the information for the following:

* 	Calories (value)
* 	Calories from fat (1 g fat = 9 calories)
* 	Total Fat (g)
*	Saturated fat (g)
*	Trans fat (g) [no recommended levels, so no % shall be given for this item]
*	Cholesterol (mg)
*	Sodium (mg)
*	Total Carbohydrate (g)
*	Fiber (g)
*	Sugars (g)
*	Protein (g)
*	Vitamins and Minerals

d)	Shall be able to provide nutritional information as

*	quantity (indicate units, which may be mg, microgram, IU)
*	% of daily recommended values (the daily value recommendation from NIH (See https://www.dsld.nlm.nih.gov/dsld/dailyvalue.jsp for daily recommended values of nutrients.).

e)	Must be able to calculate total expenditure of energy by using activity and duration information provided by the user.

f)	Must calculate BMI according to

BMI = Mass(kg)/Height(m)2

g)	Must be able to keep the history of all activities of the user.
