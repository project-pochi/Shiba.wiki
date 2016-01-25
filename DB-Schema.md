## table list
* users
* sitters
    * residence_types
    * sitter_attributes
* dogs
    * dog_types
    * dog_attributes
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
      disabled tinyint(1) not null default 0,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (id),
      KEY on_encrypted_email_address (encrypted_email_address),
      KEY on_password_hash (password_hash),
      KEY on_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### sitters
```sql
CREATE TABLE IF NOT EXISTS sitters (
      id bigint(20) unsigned not null,
      user_id bigint(20) unsigned not null,
      residence_type_id int(4) unsigned not null,
      capacity_type_id int(4) unsigned not null,
      has_dog_from int(4) unsigned not null,
      disabled tinyint(1) not null default 0,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (user_id),
      KEY on_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### residence_types
```sql
CREATE TABLE IF NOT EXISTS residence_types (
      id int(4) unsigned not null,
      residence_type varchar(32) not null default '',
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### capacity_types
```sql
CREATE TABLE IF NOT EXISTS capacity_types (
      id int(4) unsigned not null,
      capacity varchar(32) not null default '',
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### sitter_attributes

### dogs
```sql
CREATE TABLE IF NOT EXISTS dogs (
      id bigint(20) unsigned not null,
      owner_id int(20) unsigned not null,
      name varchar(32) not null default '',
      dog_type_id int(4) unsigned not null,
      gender enum('male', 'female') default null,
      birthdate date not null default '1900-01-01',
      castrated tinyint(1) not null default 0,
      disabled tinyint(1) not null default 0,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (id),
      KEY on_owner_id (owner_id),
      KEY on_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#### dog_types
```sql
CREATE TABLE IF NOT EXISTS dog_types (
      id int(4) unsigned not null,
      kind varchar(32) not null default '',
      size enum('big', 'middle', 'small') default null,
      created_at int(10) unsigned not null,
      updated_at int(10) unsigned not null,
      PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
#### dog_attributes

### reviews
```sql
```

### photos
※ 要検討