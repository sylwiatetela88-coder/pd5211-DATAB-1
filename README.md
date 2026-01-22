**Schema (MySQL v5.7)**

    CREATE TABLE patients (
      id INT Primary KEY,
      name VARCHAR(255),
      date_of_birth DATE,
      email VARCHAR(255),
      phone_number Varchar(20),
      weight DECIMAL(5,2),
      height INT
    ); 
      
    INSERT INTO patients (id, name,date_of_birth,email,phone_number,weight,height)
    VALUES
    (1, 'John Doe', '1985-06-15', 'john.doe@gmail.com','1234567890',72.50,180),
    (2,'Jane Smith','1990-03-22','jane.smith@example.com','0987654321',62.00,165),
     (3, 'James Brown','1975-11-10','james.b@company.com','555444333',88.00,175),
     (4,'Emily Davis','2000-01-05','emily.davis@web.de','111222333',58.50,170);

---

**Query #1**

    -- PUNKT 3. 
    -- a. Wszystkie dane 
    SELECT * FROM patients;

| id  | name        | date_of_birth | email                  | phone_number | weight | height |
| --- | ----------- | ------------- | ---------------------- | ------------ | ------ | ------ |
| 1   | John Doe    | 1985-06-15    | john.doe@gmail.com     | 1234567890   | 72.5   | 180    |
| 2   | Jane Smith  | 1990-03-22    | jane.smith@example.com | 0987654321   | 62.0   | 165    |
| 3   | James Brown | 1975-11-10    | james.b@company.com    | 555444333    | 88.0   | 175    |
| 4   | Emily Davis | 2000-01-05    | emily.davis@web.de     | 111222333    | 58.5   | 170    |

---
**Query #2**

    
    
    -- b.Waga>65 kg
    SELECT * FROM patients WHERE weight > 65;

| id  | name        | date_of_birth | email               | phone_number | weight | height |
| --- | ----------- | ------------- | ------------------- | ------------ | ------ | ------ |
| 1   | John Doe    | 1985-06-15    | john.doe@gmail.com  | 1234567890   | 72.5   | 180    |
| 3   | James Brown | 1975-11-10    | james.b@company.com | 555444333    | 88.0   | 175    |

---
**Query #3**

    
    
    -- c.Sortowanie wg.wzrostu malejaco
    SELECT * From patients ORDER BY height DESC;

| id  | name        | date_of_birth | email                  | phone_number | weight | height |
| --- | ----------- | ------------- | ---------------------- | ------------ | ------ | ------ |
| 1   | John Doe    | 1985-06-15    | john.doe@gmail.com     | 1234567890   | 72.5   | 180    |
| 3   | James Brown | 1975-11-10    | james.b@company.com    | 555444333    | 88.0   | 175    |
| 4   | Emily Davis | 2000-01-05    | emily.davis@web.de     | 111222333    | 58.5   | 170    |
| 2   | Jane Smith  | 1990-03-22    | jane.smith@example.com | 0987654321   | 62.0   | 165    |

---
**Query #4**

    
    
    -- PUNKT 6.
    -- a.Zmiana emaila Johna Doe
    UPDATE patients
    SET email='john.updated@gmail.com'
    WHERE name='John Doe';

There are no results to be displayed.

---
**Query #5**

    
    
    -- b.Usunięcie pacjęta o ID 3
    DELETE FROM patients WHERE id=3;

There are no results to be displayed.

---
**Query #6**

    
    
    -- c.Dodanie nowej kolumny 
    ALTER TABLE patients ADD blood_type CHAR(3);

There are no results to be displayed.

---
**Query #7**

    
    
    -- d.Aktualizacja grupy krwi(Dla pozostałych osób)
    UPDATE patients SET blood_type = '0+' WHERE name = 'John Doe';

There are no results to be displayed.

---
**Query #8**

    
    UPDATE patients SET blood_type='AB+' WHERE name='Jane Smith';

There are no results to be displayed.

---
**Query #9**

    
    UPDATE patients SET blood_type='B+' WHERE name='Emily Davis';

There are no results to be displayed.

---
**Query #10**

    
    
    -- PUNKT 7.
    -- a.Wszystkie dane po zmianach
    SELECT * FROM patients;

| id  | name        | date_of_birth | email                  | phone_number | weight | height | blood_type |
| --- | ----------- | ------------- | ---------------------- | ------------ | ------ | ------ | ---------- |
| 1   | John Doe    | 1985-06-15    | john.updated@gmail.com | 1234567890   | 72.5   | 180    | 0+         |
| 2   | Jane Smith  | 1990-03-22    | jane.smith@example.com | 0987654321   | 62.0   | 165    | AB+        |
| 4   | Emily Davis | 2000-01-05    | emily.davis@web.de     | 111222333    | 58.5   | 170    | B+         |

---
**Query #11**

    
    
    -- b.Dwa ostatnie rekordy (dla tabeli po usunieciu ID 3 zostają 3 rekordy)
    SELECT * FROM patients LIMIT 2 OFFSET 1;

| id  | name        | date_of_birth | email                  | phone_number | weight | height | blood_type |
| --- | ----------- | ------------- | ---------------------- | ------------ | ------ | ------ | ---------- |
| 2   | Jane Smith  | 1990-03-22    | jane.smith@example.com | 0987654321   | 62.0   | 165    | AB+        |
| 4   | Emily Davis | 2000-01-05    | emily.davis@web.de     | 111222333    | 58.5   | 170    | B+         |

---

[View on DB Fiddle](https://www.db-fiddle.com/)# pd5211-DATAB-1
