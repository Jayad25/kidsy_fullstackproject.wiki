## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email`           |string|not null,unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`	|datetime|	not null
`updated_at`	|datetime	|not null

* index on `username`,unique:true
* index on `session_token`,unique:true

## `products`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`seller_id`|integr|not null,indexed, foreign key
`title  `      | string    | not null, indexed
`description ` | string    | not null
`price`   | string    | not null,
`img_url` | string|not null
`created_at`	|datetime|	not null
`updated_at`	|datetime	|not null

* index on [`title`,`seller_id`], unique:true
* index on `seller_id`
* `seller_id` references `users`

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
id|integr|not null,primary key
author_id|intger|not null, indexed,foreign key
product_id|integer|not null, indexed, foreign key
review|text|
rating|intger|not null
`created_at`	|datetime|	not null
`updated_at`	|datetime	|not null

* index on [`user_id`,`product_id`],unique:true
* `product_id` references `products`
* `author_id` references `users`


## `cart`
column name     | data type | details
----------------|-----------|-----------------------
`id`|intger|not null,primary key
`user_id`|integer|not null, foreign key
`product_id`|intger|not null, foreign key
`quantity`|integer|not null
`created_at`	|datetime|	not null
`updated_at`	|datetime	|not null

* index on [`user_id`, `product_id`], unique: true
* `product_id` references `products`
* `user_id` references `users`
