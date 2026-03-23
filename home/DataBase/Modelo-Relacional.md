🧾 MODELO RELACIONAL\
👤 USER (tabla principal + jerarquía)\
USER(\
  id INT,\
  username VARCHAR(50),\
  email VARCHAR(100),\
  password VARCHAR(100),\
  fullname VARCHAR(100),\
  phone_number VARCHAR(20),\
  PRIMARY KEY(id)\
)\
🧑‍💼 GESTOR (hereda de USER)\
GESTOR(\
  id INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(id) REFERENCES USER(id)\
)\
🧑‍🔧 AUTONOMO (hereda de USER)\
AUTONOMO(\
  id INT,\
  fecha_nacimiento DATE,\
  iva DECIMAL(5,2),\
  estado_civil VARCHAR(50),\
  nombre_empresa VARCHAR(100),\
  irpf DECIMAL(5,2),\
  PRIMARY KEY(id),\
  FOREIGN KEY(id) REFERENCES USER(id)\
)\
🎯 METAS (relación con USER → 1:N)\
METAS(\
  id INT,\v
  nombre VARCHAR(100),\
  importe_objetivo DECIMAL(10,2),\
  aportado DECIMAL(10,2),\
  fecha_inicio DATE,\
  fecha_limite DATE,\
  estado VARCHAR(20),\
  id_user INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(id_user) REFERENCES USER(id)\
)\
📂 CATEGORIA\
CATEGORIA(\
  id INT,\
  nombre VARCHAR(100),\
  PRIMARY KEY(id)\
)\
💸 TRANSACCION\
\
(Relación con USER y CATEGORIA)\
\
TRANSACCION(\
  id INT\
  nombre VARCHAR(100),\
  cantidad DECIMAL(10,2),\
  tipo_iva DECIMAL(5,2),\
  tipo VARCHAR(20),\
  fecha DATE,\
  deducible BOOLEAN,\
  estado VARCHAR(20),\
  restante_actual DECIMAL(10,2),\
  id_user INT,\
  id_categoria INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(id_user) REFERENCES USER(id),\
  FOREIGN KEY(id_categoria) REFERENCES CATEGORIA(id)\
)\
🔁 TRANSACCION_RECURRENTE\
\
(Relacionada con TRANSACCION/CATEGORIA)\
\
TRANSACCION_RECURRENTE(\
  id INT
  nombre VARCHAR(100),\
  cantidad DECIMAL(10,2),\
  tipo_iva DECIMAL(5,2),\
  tipo VARCHAR(20),\
  fecha DATE,\
  deducible BOOLEAN,\
  estado VARCHAR(20),\
  recurrente BOOLEAN,\
  id_categoria INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(id_categoria) REFERENCES CATEGORIA(id)\
)\
📊 TRIMESTRE_FISCAL\
\
(Relación con AUTONOMO → 1:N)\
\
TRIMESTRE_FISCAL(\
  id INT,\
  total_ingresos DECIMAL(10,2),\
  total_gastos DECIMAL(10,2),\
  importe_deducible DECIMAL(10,2),\
  anio INT,\
  trimestre INT,\
  reserva_recomendada DECIMAL(10,2),\
  id_autonomo INT,\
  PRIMARY KEY(id),\
  FOREIGN KEY(id_autonomo) REFERENCES AUTONOMO(id)\
)\