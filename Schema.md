### **users**

| Column name        | Data type	| Details                   |
| ------------------ | ---------- | ------------------------- |
| `id`	     | integer    | not null, primary key     |
| `first_name`	      | string     | not null, indexed         |
| `last_name`	       | string     | not null, indexed         |
| `username`	       | string	    | not null, indexed, unique |
| `email`	           | string	    | not null, indexed, unique |
| `password_digest`  | string	    | not null                  | 
| `session_token`    | string     | not null, indexed, unique |
| `created_at`	     | datetime	  | not null                  |
| `updated_at`	     | datetime	  | not null                  |

>* index on first_name
>* index on last_name
>* index on username, unique: true
>* index on email, unique: true
>* index on session_token, unique: true

&nbsp;

### **watchlists**

| Column Name      | Data type	| Details                   |
| ---------------- | ---------- | ------------------------- |
| `id	`            | integer    | not null, primary key     |
| `godsend_id`        | integer    | not null, indexed, unique |
| `security_id`       | integer	  | not null, indexed, unique |
| `created_at`	   | datetime	  | not null                  |
| `updated_at`	   | datetime	  | not null                  |

>* godsend_id references users
>* index on godsend_id

&nbsp;

### **securities**

| Column Name      | Data type	| Details                   |
| ---------------- | ---------- | ------------------------- |
| `id	`            | integer    | not null, primary key     |
| `title`          | string	    | not null, indexed, unique |
| `price`          | integer	  | not null, indexed, unique |
| `p/e`            | integer    | not null, indexed, unique |
| `created_at`	   | datetime	  | not null                  |
| `updated_at`	   | datetime	  | not null                  |

>* index on title 

&nbsp;

### **trades**

| Column Name      | Data type	| Details                   |
| ---------------- | ---------- | ------------------------- |
| `id	`            | integer    | not null, primary key     |
| `security_id`       | integer	  | not null, indexed, unique |
| `godsend_id`        | integer	  | not null, indexed, unique |
| `buy`            | boolean    | not null, indexed, unique |
| `sell`           | boolean    | not null, indexed, unique |
| `price`          | integer    | not null, indexed, unique |
| `no_shares`          | integer    | not null, indexed, unique |
| `created_at`	   | datetime	  | not null                  |
| `updated_at`	   | datetime	  | not null                  |

>* index on godsend_id
>* index on stock_id 