## Modelo Relacional

### USER
USER(\
  id INT,\
  username VARCHAR(50) UNIQUE,\
  email VARCHAR(100) UNIQUE,\
  password VARCHAR(100),\
  full_name VARCHAR(100),\
  phone_number VARCHAR(20),\
  rol ENUM('gestor','autonomo'),\
  PRIMARY KEY(id)\
)

---

### GESTOR
GESTOR(\
  user_id INT,\
  PRIMARY KEY(user_id),\
  FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### AUTONOMO
AUTONOMO(\
  user_id INT,\
  birth_date DATE,\
  modulo_iva DECIMAL(5,2),\
  civil_state VARCHAR(50),\
  company VARCHAR(100),\
  irpf DECIMAL(5,2),\
  PRIMARY KEY(user_id),\
  FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### GOALS
GOALS(\
  id INT,\
  name VARCHAR(100),\
  target_amount DECIMAL(10,2),\
  start_date DATE,\
  end_date DATE,\
  completed BOOLEAN,\
  user_id INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### TRANSACTION_CATEGORY
TRANSACTION_CATEGORY(\
  id INT,\
  name VARCHAR(100),\
  user_id INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(user_id) REFERENCES USER(id)\
)

---

### TRANSACTION
TRANSACTION(\
  id INT,\
  name VARCHAR(100),\
  date DATE,\
  type ENUM('income','expense'),\
  total_amount DECIMAL(10,2),\
  iva_incluido BOOLEAN,\
  iva_percent DECIMAL(5,2),\
  client VARCHAR(100),\
  description TEXT,\
  payment_method VARCHAR(50),\
  status VARCHAR(50),\
  recurrent BOOLEAN,\
  recurrent_timer VARCHAR(50),\
  user_id INT,\
  category_id INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(user_id) REFERENCES USER(id),\
  FOREIGN KEY(category_id) REFERENCES TRANSACTION_CATEGORY(id)\
)

---

## Relaciones

- USER 1:N GOALS  \
- USER 1:N TRANSACTION_CATEGORY  \
- USER 1:N TRANSACTION  \
- TRANSACTION_CATEGORY 1:N TRANSACTION  \

---
