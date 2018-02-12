# General
## Response  
The response for all services follows the JSON API standard with the following structure:  
- {"resource":{"attribute":"value"}} OR
- {"resources":[{"attribute":"value"},{"attribute":"value"}]} OR
- {"errors":[{"id":"identifier","title":"description"}]}

Examples:  

`{"user":{"id":1, "first_name":"Arnulfo", "last_name":"Quimare", "email":"usuario_prueba@email.com", "classes_left":2,"last_class_purchased":"2016-03-09T21:33:54.386Z","picture":"url","uid":"XID3423423"}}`

`{"errors":[{"id":"not_found","title":"Not found record not found"}]}`

# Services  
## Authentication  
### Login  
POST /users/sign_in  
Logins a user  
**Parameters:**
- user = a user object
    - email (string)
    - password (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, linked}   
- headers: {access-token, uid, client, expiry, token-type}   

### Logout  
GET /logout  
Logs out a user  

### Session  
GET /session   
Obtains the logged user's session, if there's any  

**Parameters(obtained by sign up or sign in):**  
- headers: {access-token, uid, client, expiry, token-type}   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}  

### Password recovery  
POST /users/password   
Sends the request for password recovery  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - email (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}  
- token

### Password change  

The reset password e-mail will include the link: to http://n-box.com.mx?reset_password_token=[TOKEN]. The form should be submitted following these parameters:   

PUT /auth/password   
Changes the password  
**Parameters:**  
- utf8 = with value "V" (string)
- user = a user object
    - reset_password_token (string)
    - password (string)
    - password_confirmation (string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}  

### Register
POST /users/sign_up   
Registers a new user  
**Parameters:**
- user = a user object
    - first_name (string)
    - last_name (string)
    - email (required, string)
    - password (required, string)
    - password_confirmation (required, string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}   
- headers: {access-token, uid, client, expiry, token-type}   

## Users

### Update
PUT /users/[user_id]   
Edits user's attributes   
**Parameters:**
- user = a user object
    - first_name (string)
    - last_name (string)
    - password (required, string)
    - password_confirmation (required, string)   

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}  

### Send coupon by email
POST /users/[user_id]/send_coupon_by_email   
Shares the user's coupon via email.   

**Parameters:**
- email = the email to be sent to (string)
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- coupon: {coupon, email}  

## Packs
GET /packs   
Get all available packs. NOTE: attribute special_price can be null, meaning that pack doesn't have any discount.  

**Result data structure:**  
- packs: [{id, description, classes, price, special_price}]   

##Instructors   

### All instructors   
GET /instructors   
Gets all the active instructors.   

**Result data structure:**  
- instructors: [{id, first_name, last_name, email, picture, picture_2, quote, bio, active}] 

### Instructor with weekly schedules
GET /instructors/[instructor_id]   
Gets the specified instructor with all the schedules for the week (current time + 7 days).   

**Result data structure:**  


- instructors: [{id, first_name, last_name, email, picture, picture_2, quote, bio, active, weekly_schedules: {schedules: [{id, datetime, room: {id, venue: {id, name, description}, schedule_type: {id, description}, description}, available_seats, alternate_instructor: {id, first_name, last_name} }], start_day(datetime)} }]  


## Schedule Types  

### Get Schedule Types
Get /schedule_types   
Gets the schedule types available   
**Parameters:**
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- schedule_types: [{id (integer), description(string)}]  


## Schedules   

### Weekly Scope   
GET /schedules/weekly_scope   
Get all schedules for the week (current day + 8 days in advance).   

**Result data structure:**  
- {schedules: [{id, datetime, description, room: {id, venue: {id, name, description}, schedule_type: {id, description}, description}, available_seats, instructor: {id, first_name, last_name}, free, opening, alternate_instructor: {id, first_name, last_name} }], start_day(datetime)}   

### Bookings by ID
GET /schedules/[:schedule_id]/bookings   
Get all booked seats for that specific schedule.   

**Result data structure:**  
- bookings: as a station array - [{number, position, description},{number, position, description}]   

## Distributions   

### Distribution by room ID   
GET /distributions/by_room_id   

**Parameters:**  
- room_id = room id (integer)   

**Result data structure:**  
- distribution: {id, height, width, description, inactive_seats(as a number array), active_seats(as a station array - [{number, position, description},{number, position, description}]), total_seats, painted_seat_positions(string with a number of positions array)}   

## Appointments   

### Book    
POST /appointments/book   

**Parameters:**  
- schedule_id = schedule id (integer) 
- station_number = user id (integer) 
- description = optional, any description (string) 
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- appointment: {id, user_id, schedule: {id, datetime, description, schedule_type, etc}, station_number, status, start, anomaly, booked_seats(as a station array - [{number, position, description},{number, position, description}] )}   

### Cancel    
GET /appointments/[appointment_id]/cancel   

**Parameters:**  
- appointment_id = path parameter, appointment_id (integer) 
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- appointment: {id, user_id, schedule {id, datetime, description, room_id, instructor{first_name, last_name, picture...} }, station_number, status, start, anomaly, booked_seats(as a station array - [{number, position, description},{number, position, description}] )}   

### Edit station number    
POST /appointments/[appointment_id]/edit_station_number   

**Parameters:**  
- appointment_id = path parameter, appointment_id (integer) 
- station_number = post parameter, new station number (integer)
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- appointment: {id, user_id, schedule {id, datetime, description, room_id, instructor{first_name, last_name, picture...} }, station_number, status, start, anomaly, booked_seats(as a station array - [{number, position, description},{number, position, description}] )}   

### Weekly scope    

GET /appointments/weekly_scope_for_user   
Gets all appointments (BOOKED and CANCELLED) for the week (current day + 7 days in advance).   

**Parameters:**  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- appointments: [{id, user_id, schedule: {id, datetime, room_id, description, instructor: {id, first_name, last_name...} }, station_number, status, start, anomaly, booked_seats(as a station array - [{number, position, description},{number, position, description}] )}]   

### Historic    

GET /appointments/historic_for_user   
Gets all appointments (CANCELLED and FINALIZED) that happened before the current time.   

**Parameters:**  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- appointments: [{id, user_id, schedule: {id, datetime, description, room_id, instructor: {id, first_name, last_name...} }, station_number, status, start, anomaly, booked_seats(as a station array - [{number, position, description},{number, position, description}] )}]   

## Purchases   

### Charge    
POST /purchases/charge   

**Parameters:**  
- pack_id = pack id (integer) 
- price = pack price or special price (string or float) 
- uid = conekta card id (string) 
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
- purchase: {id, user_id, pack_id, uid (conekta internal id), object (conekta purchase summary), livemode (boolean), status, description, amount, currency, payment_method (conekta payment object), details (conekta purchase details)}   

## Cards

### Create 
POST /cards/register_for_user   
Creates a card for logged in user.   

**Parameters:**
- token = Conekta created card token (string)  
- phone = Phone associated to the card (format validation required - 8 digits as string)  
- headers: {access-token, uid, client, expiry, token-type} 

**Result data structure:**  
- card: {user_id, uid, active, last4, exp_month, exp_year, name, phone, primary, brand (VISA, MC, AMERICAN_EXPRESS)}  

### Delete 
POST /cards/delete_for_user   
Deletes a card for logged in user. If the user has only one card, it can't be deleted. If the user deletes a primary card, the primary attribute gets assigned to the next registered card.  

**Parameters:**
- card_uid = Conekta card ID (string)  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
User's cards left. 
- cards: [{user_id, uid, active, last4, exp_month, exp_year, name, phone, primary, brand (VISA, MC, AMERICAN_EXPRESS)}]  

### Set primary 
POST /cards/set_primary_for_user   
Sets a new primary card.  

**Parameters:**
- card_uid = Conekta card ID (string)  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
The new primary card. 
- card: {user_id, uid, active, last4, exp_month, exp_year, name, phone, primary, brand (VISA, MC, AMERICAN_EXPRESS)}  

### Get primary 
GET /cards/get_primary_for_user   
Gets the logged in user's primary card.  

**Parameters:**  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**  
The primary card. 
- card: {user_id, uid, active, last4, exp_month, exp_year, name, phone, primary, brand (VISA, MC, AMERICAN_EXPRESS)}  

### Get all cards 
GET /cards/get_all_for_user   
Gets all the logged in user's cards.  

**Parameters:**  
- headers: {access-token, uid, client, expiry, token-type}  

**Result data structure:**   
- cards: [{user_id, uid, active, last4, exp_month, exp_year, name, phone, primary, brand (VISA, MC, AMERICAN_EXPRESS)}]  

## Discounts  

### Validate with coupon
POST /discounts/validate_with_coupon   
Validates the coupon and returns the final price to be paid.  
**Parameters:**
- coupon = the coupon (string)  
- pack_id = the id of the pack to be purchased (integer)  
- headers: {access-token, uid, client, expiry, token-type} 

**Result data structure:**  
- discount: {final_price (float), initial_price (float), coupon, discount (float)}   

### Validate with credits
POST /discounts/validate_with_credits   
Validates the credit and returns the final price to be paid.  
**Parameters:**
- pack_id = the id of the pack to be purchased (integer)  
- headers: {access-token, uid, client, expiry, token-type} 

**Result data structure:**  
- discount: {final_price (float), initial_price (float), final_credits (float), initial_credits (float)}   

## N-bici integration  

### Remote Authentication   
POST /users/remote_authenticate   
Does the initial login for migrating accounts.   
**Parameters:**  
- email = the email for logging into N-bici  
- password = the password associated to the account  

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}   

### Synchronize Accounts   
POST /users/synchronize_accounts   
Sets the new user and new password into both systems.   
**Parameters:**  
- email = the email that will be the new username  
- password = the new password associated to the account  

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}   

### Migrate Accounts   
POST /users/migrate_accounts   
Migrates the N-box credits into N-bici, and marks the user with the 'linked' attribute as true .     

**Result data structure:**  
- user: {id, first_name, last_name, email, classes_left, last_class_purchased, picture, uid, active, coupon, credits, linked}  

