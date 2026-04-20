**USERS** (id (PK), username, email, password, full_name, phone_number, rol)

**GESTORES** (user_id (PK+FK))

**AUTONOMOS** (user_id (PK+FK),dni, birth_date, modulo_iva, civil_state, company, irpf)

**GOALS** (id (PK), user_id (FK), name, target_amount, start_date, end_date, completed)

**TRANSACTION_CATEGORY** (id (PK), name, user_id (FK))

**TRANSACTIONS** (id (PK), user_id (FK), category_id (FK), name, date, type, total_amount, iva_percent, client, description, payment_method, status, recurrent, recurrent_timer)

## Relaciones

- USER 1:N GOALS \\
- USER 1:N TRANSACTION_CATEGORY \\
- USER 1:N TRANSACTION \\
- TRANSACTION_CATEGORY 1:N TRANSACTION \\

---

# **TABLES**

### **USER**

(\
id INT,\
username VARCHAR(50) UNIQUE,\
email VARCHAR(100) UNIQUE,\
password VARCHAR(100),\
full_name VARCHAR(100),\
phone_number VARCHAR(20),                                                                                                                                         avatar VARCHAR(50)\
rol ENUM('gestor','autonomo'),\
PRIMARY KEY(id)\
)

---

### **GESTOR**

(\
user_id INT,\
PRIMARY KEY(user_id),\
FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### **AUTONOMO**

(\
user_id INT,\
birth_date DATE,                                                                                                                                                                          dni VARCHAR(9),\
modulo_iva DECIMAL(5,2),\
civil_state ENUM('soltero','casado','divorciado', 'separado','viudo','pareja_de_hecho'),\
company VARCHAR(100),\
irpf DECIMAL(5,2),\
PRIMARY KEY(user_id),\
FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### **GOALS**

(\
id INT,\
user_id INT,\
name VARCHAR(100),\
target_amount INT,\
start_date DATE,\
end_date DATE,\
completed BOOLEAN,\
PRIMARY KEY(id),\
FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### **TRANSACTION_CATEGORY**

(\
id INT,\
name VARCHAR(100),\
user_id INT,\
PRIMARY KEY(id),\
FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### **TRANSACTION**

(\
id INT,\
user_id INT,\
category_id INT,\
name VARCHAR(100),\
date DATE,\
type ENUM('income','expense'),\
total_amount DECIMAL(10,2),\
iva_percent DECIMAL(5,2),\
client VARCHAR(100),\
description TEXT,\
payment_method VARCHAR(50),\
status BOOLEAN,\
recurrent BOOLEAN,\
recurrent_timer VARCHAR(50),\
PRIMARY KEY(id),\
FOREIGN KEY(user_id) REFERENCES USER(id),\
FOREIGN KEY(category_id) REFERENCES TRANSACTION_CATEGORY(id)\
)