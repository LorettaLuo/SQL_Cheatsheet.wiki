## Text extraction 
```Swift
where phone_number REGEXP '^1-[0-9]{3}-[0-9]{3}-[0-9]{4}$'
or phone_number REGEXP '^\\(1\\)[0-9]{3}-[0-9]{3}-[0-9]{4}$'
```