# Modelo Relacional escrito

#### **USERS** (id (PK), username, email, password, full_name, phone_number, rol)

#### **GESTORES** (user_id (PK+FK))

#### **AUTONOMOS** (user_id (PK+FK), birth_date, modulo_iva, civil_state, company, irpf)

#### **GOALS** (id (PK), user_id (FK), name, target_amount, start_date, end_date, completed)

#### **TRANSACTION_CATEGORY** (id (PK), name, user_id (FK))

#### **TRANSACTIONS** (id (PK), user_id (FK), category_id (FK), name, date, type, total_amount, iva_percent, client, description, payment_method, status, recurrent, recurrent_timer)

---

## Relaciones

- USER 1:N GOALS \\
- USER 1:N TRANSACTION_CATEGORY \\
- USER 1:N TRANSACTION \\
- TRANSACTION_CATEGORY 1:N TRANSACTION \\

---