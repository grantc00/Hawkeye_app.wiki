# Database Schema

## Users
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| first_name      | String(255)  | Not Null          |
| last-name       | String(255)  | Not Null          |
| email           | String(255)  | Not Null, Unique  |
| buying_power    | Int          | Not Null          |
| password        | String(255)   | Not Null          |
| created_at      | Date         | Not Null          |
| updated_at	  | Date         | Not Null          |
* `email unique:true`


## Stocks
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| name            | String(255)  | Not Null          |
| ticker          | String(4)    | Not Null, unique  |
| price           | Int          | Not Null          |
| about           | String(1200) | Not Null          |
| created_at      | Date         | Not Null          |
| updated_at	  | Date         | Not Null          |
* `ticker unique:true`


## Assets
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| user_id         | Int          | Not Null, FK      |
| stock_id        | Int          | Not Null, FK      |
| ticker          | String(4)    | Not Null, FK      |
| cost            | Int          | Not Null          |
| shares          | Int          | Not Null          |
| created_at      | Date         | Not Null          |
| updated_at	  | Date         | Not Null          |
* `user_id` references `users`
* `stock_id` references `stocks`


## WatchLists
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| user_id         | Int          | Not Null, FK      |
| stock_id        | Int          | Not Null, FK      |
| title           | String(50)   | Not Null          |
| emoji           | String       | Not Null          |
| created_at      | Date         | Not Null          |
| updated_at	  | Date         | Not Null          |
* `user_id` references `users`
* `stock_id` references `stocks`

## WatchListsStocks
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| watchlist_id    | Int          | Not Null, FK      |
| ticker          | String(4)    | Not Null, FK      |