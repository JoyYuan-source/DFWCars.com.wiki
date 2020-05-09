# Introduction of DFWCars.com 
DFWCars.com is a leader solution provider that enables customers to buy and sell cars through a digital marketplace. DFWCars.com application was founded in 2019 in Dallas, Texas by a group of SMU students who sense an opportunity to help students get a better online car-shopping experience. The application provides a variety of information about different cars and dealerships for customers to obtain. We believe that this application will  enable students to overcome many challenges such as communication, transportation, and system and process familiarity. In addition, we are confident that our data-driven engine search will smooth the hectic process and enrich it with reliable and accurate information about cars and dealerships. 

# Scope of the Project 
The website will provide users (students) to buy and sell cars in the DFW area. The users are provided with options to input their personal information, preferences and budget into the application, and the algorithm behind will return recommendations. Students are provided with insights of the nearest dealers and private sellers including their rating, location, and a history of their vehicles sales.  The website provides students with the cars’ information that best fit their needs as below :    
● Customer: Student ID, budget, preference (make, model, year...etc.)  

● Location: Longitude, Latitude, zip code, City, School  

● Cars: VIN #, manufacture, model, year, features, Carfax report, mileage, type  
 
● Price: fair price, sale price ● Recommendation: dealer rating, customer feedback  

# Goals of the Project
The intended users for this database are students including international students from different universities  and different dealerships in the DFW area. The database will facilitate the process of buying a car for international students attending universities in the US. The application will increase efficiency in the car search by providing a special feature that enables verified students to get special promotions, and offer the eligibility of payment plan without the need of social security number.  This application benefits the dealers as well , since it assists in generating more revenues by increasing their car sales. 

# Conceptual Design & Logical Design 
## Tables Contained in E-R Diagram: 
● Student – Information from students such as his ID and unique password to make use of the app.  
Includes: Student_ Id and Student_PW 
 
● Order - Basic information that distinguishes each order.  
Includes:  Order_Id, Year, Month, Day, Vin, Sold_Price, Student_ID 
 
● Vehicle Info - Descriptive information of the cars. Includes:  
VIN, price, year, manufacturer, make, odometer, paint_color, image_url, Dealer_ID 
 
● Car Check –   Information to check background information from cars.  
 Includes: VIN, title_status, condition, report_link, Score 
 
● Dealer -Personal information from dealers including location from nearest dealers.   
Includes: Dealer_ID, Dealer_Name, Address, Phone, Latitude, Longitude 

## Reasons for E-R Diagram Design: 
DFWCars.com is an app that provides competitive prices and accurate information about cars in the U.S. market for students. Our operational database/UI is focused exclusively to the following business units: Students and Car Dealers. We picked these entities due to their strong relationship on each other. The system can be managed by dealers/car sellers in order to record all aspects pertinent to the car information and their personal information. 

## Dataset 
The data used in our project was found on Kaggle – Kaggle Data. Since the dataset was not exhaustive, we had to generate a database demo and merge it with the original dataset from Kaggle. However,  Latitude, Longitude and Student ID was generated due to privacy measures. 

## ER-Diagram 
We have three main tables including student, vehicle information and dealer information in the ER-Diagram (Exhibit 1).  

1-The student table: consists of student id and the student password to log into the application. Student Id is the primary key of the student table and the foreign key for the Order table. When a student signs up for the system, the UI generates a unique password for them. 

2-The Vehicle Info table:  has the VIN as its primary key. Based on the primary key, we can get the details of the cars. Dealers can list their cars by inputting price, year, manufacturer, make, odometer, paint color and even attach an image of the car. Once the car is listed into the database, it will automatically upload as part of the inventory and then when a customer makes an order it will be removed from the list of cars available and moved to the orders table. 

3-The dealer information table: uses Dealer_ID as its primary key and connects with the other two tables as a foreign key. The dealer information tables contain details pertaining to the seller of the car. Besides having personal information from the dealer in order to contact them, the table contains the physical location of the car (latitude and longitude). 

In addition, we included a car check table that allows buyers to make a check of the title status, condition, report and score of the car. This table was created in order to promote the security of the buyer and prevent any potential illegal origin, stolen cars, unauthorized software, etc. 

### Relationships / CRUD OPERATIONS 
![](![Relationships -CRUD OPERATIONS](https://user-images.githubusercontent.com/65084653/81484195-5e240000-9209-11ea-9370-44f1167f3918.PNG))
