## ER (Entity Relationship) diagram for the system
The ER diagram for the SQL database.

![ER Diagram – J S – no_text](https://user-images.githubusercontent.com/51679965/81697573-6b3d2b00-9465-11ea-8b02-0b49dcaca81f.png)
[Attachment: ER diagram](https://user-images.githubusercontent.com/51679965/81697573-6b3d2b00-9465-11ea-8b02-0b49dcaca81f.png)

***

### Detailed setup of DB:

_Where \* signalise foregin key, and \_[attribute]\_ signalise primary key._

**Delivery**(\_delivery_id\_, delivery_option, price)

**Place**(\_zip_code\_, province)

**Reference**(\_ref_id\_, name, phone)

**Category**(\_category_id\_, name, description)

**Order_status**(\_status_id\_, status_name)

**Type**(\_type_id\_, name, batch_size)

**Bag**(\_bag_id\_, size, grams)

**Customer**(\_customer_id\_, name, address, phone, org_number, email, active, password, subscription, zip_code*, ref_id*)

**Token**(\_token_id\_, token ,customer_id*)

**Ground_level**(\_ground_level_id\_, level_name, grinding_fee)

**Coffee**(\_coffee_id\_, name, description, category_id*)

**Order**(\_order_id\_, order_date, info, delivery_date, production_date, customer_id*, order_status_id*, delivery_id*, ref_id*)

**Fixed_order**(\_fixed_id\_, interval, day_of_week, active, order_id*)

**Customer_coffee**(\_customer_coffee_id, coffee_id*, customer_id*\_, price)

**Order_coffee**(\_order_coffee_id, order_id*, coffee_id*\_, quantity, ground_level_id*, bag_id*)

**Coffee_type**(\_cof_type_id\_, coffee_id*, type_id*)

**Bag_customer**(\_bag_customer_id, customer_id*, bag_id*\_)

**Jacobsen_svart**(\_user_id\_, email, superuser, phone, password, secret)

**Constants**(weight_loss, avg_batcher_pr_hour, grinding_fee, order_before_prod_day)

**Prod_day**(\_prod_day_id\_, day_of_week)

**Delivery_day**(\_del_day_id\_, day_of_week)

***

[Back](Demands) - [Home](Home)