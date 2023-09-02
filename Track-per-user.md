- I want to save & track on per user basis along with date & time

current expense table:
id is primary key
type of expense
amount of expense
date of creation & expiration

Proposed:
primary key should be (id + user_id) in expense table (similar to income table)
Maintain other table for user_id to user_details mapping => could it be nosql like mongodb, elastic search??
each api will be called for each user
keep saving date => build logic on dates for each user.
 >>>> Can use mongodb along with mysql for keeping the user details => https://github.com/iftee-hussain/spring-mongo-mysql/blob/master/src/main/resources/application.properties