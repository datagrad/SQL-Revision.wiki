
```
ALTER TABLE email_address
ADD CONSTRAINT
FK_email_address_person
FOREIGN KEY 
(email_address_person_id)
REFERENCES
person
(person_id);
```