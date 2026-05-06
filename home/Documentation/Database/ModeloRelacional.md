**USERS** (id (PK), username, email, password, full_name, phone_number, rol, email_verified_at, avatar)

**AUTONOMOS** (user_id (PK+FK), dni, birth_date, modulo_iva, civil_state, company, irpf)

**GOALS** (id (PK), user_id (FK), name, target_amount, current_amount, start_date, end_date, completed)

**CATEGORIES** (id (PK), name, icon, color, user_id (FK))

**BILLS** (id (PK), user_id (FK), category_id (FK), name, date, type, total_amount, iva_percent, client, description, payment_method, plazos)

**RECURRENT_TRANSACTIONS** (id (PK), user_id (FK), category_id (FK), name, type, total_amount, iva_percent, client, description, payment_method, frequency, start_date, next_run_date, end_date, active, is_deductible, deductible_percent, tax_note, last_generated_at)

**TRANSACTIONS** (id (PK), user_id (FK), recurrent_transaction_id (FK), category_id (FK), bill_id (FK), name, date, type, total_amount, iva_percent, client, description, payment_method, status, recurrent, recurrent_timer, is_deductible, deductible_percent, tax_note)

**Relaciones**

**USER 1:1 GESTOR \
USER 1:1 AUTONOMO \
USER 1:N GOALS \
USER 1:N CATEGORIES \
USER 1:N BILLS \
USER 1:N RECURRENT_TRANSACTIONS \
USER 1:N TRANSACTIONS \
CATEGORIES 1:N BILLS \
CATEGORIES 1:N RECURRENT_TRANSACTIONS \
CATEGORIES 1:N TRANSACTIONS \
BILLS 1:N TRANSACTIONS \
RECURRENT_TRANSACTIONS 1:N TRANSACTIONS** 