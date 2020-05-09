

### Relationships / CRUD OPERATIONS 

![Relationships -CRUD OPERATIONS](https://user-images.githubusercontent.com/65084653/81484195-5e240000-9209-11ea-9370-44f1167f3918.PNG)

# Shiny/UI 
We designed a Shiny application that interacts with MySQL database and performs CRUD operations. We read data from MySQL database and used R to analyze car data. The functions of the Shiny application are listed below. 

## Two accounts
In our dashboard, we designed two types of user accounts. One is for administrator, the other is for customers. The administrator has access to all the car data in database and can edit, delete any information. The customer account is for end users where they can search and enter new car’s information.

## Two search functions
two search functions where we allow our users to do some basic search operations. The “Buy a car” enables customers to enter any specs of the car they want. The “Sell a car” enables customer to enter any information of the car they want to sell.  

## Insert, Update, and Delete functions
The insert function enables internal users to add a car with detailed information: name of the car, year, price, manufacture, and image URL. Besides, we also created update function, where users can edit the information they entered before. Finally, delete function could be used to delete any car by administrator. Once the car is sold, the information related to this car will be automatically deleted from vehicle database and pasted to order database. However, due to security control, external users are not allowed to delete any cars. 

## Analytics
● Market share - Users can visualize the different demand for a variety of car models  

● Car recommendation  - Users can obtain recommendations on car models based on customers inputting features  
  
● Inventory management- Users have the opportunity to manage prices and inventory by visualizing customers demand  

● Sellers map - Users can view dealerships’ locations on a map  

# Appendix
_**Data Dictionary**_

![Data Dictionary](https://user-images.githubusercontent.com/65084653/81484187-582e1f00-9209-11ea-9ba9-1cafe8d8f651.PNG)  



_**This exhibit shows that the users need to register in order to use the service provided,  students and dealers need to have users to improve reliability and credibility**_

![UI1](https://user-images.githubusercontent.com/65084653/81484197-5fedc380-9209-11ea-8aa1-eb53b3a2689e.PNG)  



_**This exhibit shows the buy page for students where they can input features to get filtered car  results**_

![UI2](https://user-images.githubusercontent.com/65084653/81484199-6419e100-9209-11ea-9a0c-a93a9c28ae00.PNG)  



_**This exhibit shows the page for selling a car ( both users dealers and students), users here need  to input cars information correctly in order to match with customers features**_

![UI3](https://user-images.githubusercontent.com/65084653/81484202-67ad6800-9209-11ea-9abd-781a63a55551.PNG)  



_**The Exhibit shows the dealers information page which provide users with dealer maps and  information of cars that they have in their wishing list**_

![UI4](https://user-images.githubusercontent.com/65084653/81484203-6aa85880-9209-11ea-9370-014f648a3e64.PNG)  



_**This Exhibit show a video tab page, those videos will assist customers in buying skills such as  negotiation ,  communication and driving tests**_

![UI5](https://user-images.githubusercontent.com/65084653/81484207-6ed47600-9209-11ea-876c-c667d6f48448.PNG)  



_**The about page tab will tell a story about the website founders and application goals**_

![UI6](https://user-images.githubusercontent.com/65084653/81484213-7267fd00-9209-11ea-8f3c-753f0dab0d1e.PNG)  



_**This is a special page will help users to manage their inventory specifically for dealers by searching the different demand for different car models**_

![UI7](https://user-images.githubusercontent.com/65084653/81484216-74ca5700-9209-11ea-8476-d3b286c14670.PNG)  



_**This Analyze page shows a distribution to inform customers about the overall demand for car models in the market**_

![UI8](https://user-images.githubusercontent.com/65084653/81484217-772cb100-9209-11ea-937b-df8576c58969.PNG)  



_**The line is a simple linear regression between price and mileage. The black dot above the average line suggests a high price and the dot below the line suggests a good deal for customers**_

![UI9](https://user-images.githubusercontent.com/65084653/81484221-798f0b00-9209-11ea-9463-32b40a143aa9.PNG)


