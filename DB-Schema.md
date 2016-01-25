## table list
* users
* sitters
    * residence_types
* dogs
* reviews
* photos

## table schema
### users
```sql
CREATE TABLE IF NOT EXISTS users (
      id bigint(20) unsigned not null,
      first_name varchar(32) not null default '',
      last_name varchar(32) not null default '',
      encrypted_email_address varchar(100) not null default '',
      encrypted_phone_number varchar(100) not null default '',
      encrypted_zip_code varchar(100) not null default '',
      password_hash varchar(100) not null default '',
      gender enum('male', 'female') default null,
      birthdate date not null default '1900-01-01',
      disabled int(4) unsigned not null,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (user_id),
      KEY on_encrypted_email_address (encrypted_email_address),
      KEY on_password_hash (password_hash),
      KEY on_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### sitters
```sql
CREATE TABLE IF NOT EXISTS sitters (
      user_id bigint(20) unsigned not null,
      residence_type_id int(4) unsigned not null,
      has_dog_from int(4) unsigned not null,
      disabled int(4) unsigned not null,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (user_id),
      KEY on_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### residence_types

### dogs
```sql
```

### reviews
```sql
```

### photos
```sql
```