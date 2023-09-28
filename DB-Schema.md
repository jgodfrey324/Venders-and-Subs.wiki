# DB Schema Design:

### USERS -> 
* `first_name = string`
* `last_name = string`
* `username = string`
* `password = hashed_password`

### COMPANIES ->
* `company_name = string`
* `address = string`
* `address_2 = string`

### ZIPS -> 
`zip_code = integer` (maybe string)

### CITIES -> 
`city = string`

### STATES -> 
`state = string`

### CONTACTS -> 
* `first_name = string`
* `last_name = string`
* `phone_number = integer` (maybe string or phone input)
* `cell_number = integer` (^)
* `fax_number = integer` (^)
* `email = string` (or email input)

### DESCRIPTIONS ->
`description = string`

### CATEGORIES ->
`category = string`

### LISTS ->
`list = integer`

### TAXES ->
* `tax_pdf = string` (AWS link?)
* `entry_id = FOREIGN_KEY integer`

### LISCENSES ->
* `license_number = integer` (or string)
* `entry_id = FOREIGN_KEY integer`

### (may be another licensing table)

### ENTRIES ->
* `company_id = FOREIGN_KEY integer`
* `city_id = FOREIGN_KEY integer`
* `state_id = FOREIGN_KEY integer`
* `zip_id = FOREIGN_KEY integer`
* `contact_id = FOREIGN_KEY integer`
* `description_id = FOREIGN_KEY integer`
* `category_id = FOREIGN_KEY integer`
* `list_id = FOREIGN_KEY integer`
* `user_id = FOREIGN_KEY integer`

