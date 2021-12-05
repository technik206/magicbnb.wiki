
![](https://res.cloudinary.com/blvckmagic/image/upload/v1638664600/magicbnb/Image_12-4-21_at_4.36_PM_gx2sf7.jpg)


## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| username      	| varchar(30)  	| unique, not null      |
| firstName     	| varchar(50)  	| not null         	|
| lastName      	| varchar(50) 	| not null      	|
| email           	| varchar(100) 	| unique, not null 	|
| hashedPassword	| varchar(255) 	| not null         	|
| houseAllegiance	| varchar(30) 	|               	|
| createdAt     	| timestamp 	| not null         	|
| updatedAt	        | timestamp 	| not null         	|

***

## Spots Table
| column_name 	| column_type 	| constraints                                    	|
|-------------	|-------------	|------------------------------------------------	|
| id          	| int         	| PK, not null                                   	|
| userId    	| int    	| not null, foreign-key (references users table)       	|
| address   	| varchar      	| not null                                       	|
| city  	| varchar      	| not null                                       	|
| country    	| varchar      	| not null                                      	|
| lat   	| decimal     	|                                                	|
| lng    	| decimal      	|                                                	|
| name    	| varchar(255)  | not null                                       	|
| price   	| decimal      	| not null                                       	|
| createdAt   	| timestamp    	| not null                                       	|
| updatedAt   	| timestamp    	| not null                                       	|

Foreign key constraints: <br>
"Spots_userId_fkey" <br>
FOREIGN KEY ("userId") <br>
REFERENCES "Users" (id) <br>

***

## Images Table
| column_name 	| column_type 	| constraints                                        	|
|-------------	|-------------	|----------------------------------------------------	|
| id          	| int         	| PK, not null                                       	|
| spotId     	| int         	| not null, foreign-key (references spots table)     	|
| url   	| varchar      	| not null                                      	|
| createdAt	| timestamp    	| not null                                      	|
| updatedAt    	| timestamp    	| not null                                           	|


Foreign key constraints: <br>
"Images_spotId_fkey" <br>
FOREIGN KEY ("spotId") <br>
REFERENCES "Spots" (id) <br>

***

## Reviews Table
| column_name 	| column_type 	| constraints                                      	|
|-------------	|-------------	|--------------------------------------------------	|
| id          	| int         	| PK, not null                                     	|
| review      	| text     	| not null                                         	|
| userId     	| int         	| not null, foreign-key (references users table)   	|
| spotId   	| int         	| not null, foreign-key (references spots table) 	|
| createdAt    	| timestamp    	| not null                                         	|
| updatedAt     | timestamp	| not null                                         	|


Foreign key constraints: <br>
"Reviews_userId_fkey" <br>
FOREIGN KEY ("userIdd") <br>
REFERENCES "Users" (id) <br>

"Reviews_spotId_fkey" <br>
FOREIGN KEY ("spotId") <br>
REFERENCES "Spots" (id) <br>

***

## Bookings Table
| column_name 	| column_type 	| constraints                                      	|
|-------------	|-------------	|--------------------------------------------------	|
| id          	| int         	| PK, not null                                     	|
| userId     	| int         	| not null, foreign-key (references users table)   	|
| spotId   	| int         	| not null, foreign-key (references spots table) 	|
| startDate    	| datetime     	| not null                                         	|
| endDate       | datetime     	| not null                                         	|
| createdAt    	| timestamp    	| not null                                         	|
| updatedAt     | timestamp    	| not null                                         	|


Foreign key constraints: <br>
"Bookings_userId_fkey" <br>
FOREIGN KEY ("userIdd") <br>
REFERENCES "Users" (id) <br>

"Bookings_spotId_fkey" <br>
FOREIGN KEY ("spotId") <br>
REFERENCES "Spots" (id) <br>