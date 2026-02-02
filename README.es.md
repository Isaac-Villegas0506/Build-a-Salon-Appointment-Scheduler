# Programador de Citas de Salón

[🇪🇸 Leer en Español](#versión-en-español) | [🇬🇧 Read in English](./README.md)

---

## ⚠️ IMPORTANTE - LEE ESTO PRIMERO

### 📋 **¡Todos los Comandos Están Listos para Copiar y Pegar!**
Cada comando en este tutorial está diseñado para ser **copiado y pegado directamente** en tu terminal. ¡No necesitas modificar nada!

### 🔄 **¿Tienes Problemas? ¡Empieza de Cero!**
Si estás experimentando problemas con un proyecto existente:

1. **Elimina tu base de datos anterior:**
   ```bash
   psql --username=freecodecamp --dbname=postgres -c "DROP DATABASE IF EXISTS salon;"
   ```

2. **Elimina los archivos del proyecto anterior:**
   ```bash
   rm -rf salon.sh salon.sql
   ```

3. **Sigue este tutorial desde el principio** - ¡Todos los comandos están listos para copiar y pegar!

---

## Versión en Español

### Descripción del Proyecto
Este proyecto crea un programa interactivo en Bash que usa PostgreSQL para rastrear clientes y citas de un salón.

### Requisitos Previos
- PostgreSQL instalado
- Acceso a la terminal `psql`
- Conocimientos básicos de SQL y scripting en Bash

---

## Tutorial Completo Paso a Paso

### Paso 1: Crear la Base de Datos

Conéctate a PostgreSQL:
```bash
psql --username=freecodecamp --dbname=postgres
```

Dentro del prompt de PostgreSQL, ejecuta:
```sql
CREATE DATABASE salon;
\c salon

CREATE TABLE customers (
  customer_id SERIAL PRIMARY KEY,
  phone VARCHAR UNIQUE NOT NULL,
  name VARCHAR NOT NULL
);

CREATE TABLE services (
  service_id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL
);

CREATE TABLE appointments (
  appointment_id SERIAL PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(customer_id),
  service_id INT NOT NULL REFERENCES services(service_id),
  time VARCHAR NOT NULL
);

INSERT INTO services(name) VALUES('cut'), ('color'), ('perm'), ('style'), ('trim');

\q
```

---

### Paso 2: Crear el Script del Salón

Crea el archivo `salon.sh`:
```bash
cat > salon.sh << 'EOF'
#!/bin/bash

PSQL="psql -X --username=freecodecamp --dbname=salon --tuples-only -c"

echo -e "\n~~~~~ MY SALON ~~~~~\n"

MAIN_MENU() {
  if [[ $1 ]]
  then
    echo -e "\n$1"
  fi

  AVAILABLE_SERVICES=$($PSQL "SELECT service_id, name FROM services ORDER BY service_id")
  
  echo -e "Welcome to My Salon, how can I help you?\n"
  echo "$AVAILABLE_SERVICES" | while read SERVICE_ID BAR SERVICE_NAME
  do
    echo "$SERVICE_ID) $SERVICE_NAME"
  done
  
  read SERVICE_ID_SELECTED

  SERVICE_NAME=$($PSQL "SELECT name FROM services WHERE service_id = $SERVICE_ID_SELECTED" | sed 's/^ *//;s/ *$//')
  
  if [[ -z $SERVICE_NAME ]]
  then
    MAIN_MENU "I could not find that service. What would you like today?"
  else
    echo -e "\nWhat's your phone number?"
    read CUSTOMER_PHONE

    CUSTOMER_NAME=$($PSQL "SELECT name FROM customers WHERE phone = '$CUSTOMER_PHONE'" | sed 's/^ *//;s/ *$//')

    if [[ -z $CUSTOMER_NAME ]]
    then
      echo -e "\nI don't have a record for that phone number, what's your name?"
      read CUSTOMER_NAME

      INSERT_CUSTOMER_RESULT=$($PSQL "INSERT INTO customers(name, phone) VALUES('$CUSTOMER_NAME', '$CUSTOMER_PHONE')")
    fi

    CUSTOMER_ID=$($PSQL "SELECT customer_id FROM customers WHERE phone='$CUSTOMER_PHONE'" | sed 's/^ *//;s/ *$//')

    echo -e "\nWhat time would you like your $SERVICE_NAME, $CUSTOMER_NAME?"
    read SERVICE_TIME

    INSERT_APPOINTMENT_RESULT=$($PSQL "INSERT INTO appointments(customer_id, service_id, time) VALUES($CUSTOMER_ID, $SERVICE_ID_SELECTED, '$SERVICE_TIME')")

    echo -e "\nI have put you down for a $SERVICE_NAME at $SERVICE_TIME, $CUSTOMER_NAME."
  fi
}

MAIN_MENU
EOF
```

---

### Paso 3: Establecer Permisos de Archivo

Haz el script ejecutable:
```bash
chmod +x salon.sh
```

---

### Paso 4: Probar el Script

Ejecuta el script:
```bash
./salon.sh
```

**Prueba 1 (Cliente Nuevo):**
```
~~~~~ MY SALON ~~~~~

Welcome to My Salon, how can I help you?

1) cut
2) color
3) perm
4) style
5) trim
1

What's your phone number?
555-555-5555

I don't have a record for that phone number, what's your name?
Fabio

What time would you like your cut, Fabio?
10:30

I have put you down for a cut at 10:30, Fabio.
```

**Prueba 2 (Cliente Existente):**
```
~~~~~ MY SALON ~~~~~

Welcome to My Salon, how can I help you?

1) cut
2) color
3) perm
4) style
5) trim
2

What's your phone number?
555-555-5555

What time would you like your color, Fabio?
11am

I have put you down for a color at 11am, Fabio.
```

---

### Paso 5: Crear Volcado de Base de Datos

Genera el archivo de volcado SQL:
```bash
pg_dump -cC --inserts -U freecodecamp salon > salon.sql
```

---

### Paso 6: Verificar tus Archivos

Verifica que tienes ambos archivos requeridos:
```bash
ls -la salon.sh salon.sql
```

Deberías ver:
- ✅ `salon.sh` - Script interactivo de programación de citas
- ✅ `salon.sql` - Archivo de volcado de la base de datos

---

## Verificación de la Base de Datos

Para verificar que los datos se insertaron correctamente:

```bash
psql --username=freecodecamp --dbname=salon
```

Dentro de PostgreSQL:
```sql
-- Verificar servicios (deben ser 5)
SELECT * FROM services;

-- Verificar clientes
SELECT * FROM customers;

-- Verificar citas
SELECT * FROM appointments;

-- Salir
\q
```

---

## Comportamiento Esperado

1. **Mostrar Servicios**: Muestra lista numerada de 5 servicios
2. **Servicio Inválido**: Vuelve a mostrar el menú con mensaje de error
3. **Cliente Nuevo**: Pide nombre y teléfono, guarda en la base de datos
4. **Cliente Existente**: Reconoce el número de teléfono, usa el nombre guardado
5. **Confirmación de Cita**: Muestra mensaje de confirmación formateado
6. **Finalización del Script**: El script termina después de cada cita

---

## Solución de Problemas

### El script no se ejecuta
Asegúrate de haberle dado permisos de ejecución:
```bash
chmod +x salon.sh
```

### La base de datos no existe
Verifica que la base de datos fue creada:
```bash
psql --username=freecodecamp --dbname=postgres -c "\l"
```

### Los servicios no se muestran
Verifica que los servicios fueron insertados:
```bash
psql --username=freecodecamp --dbname=salon -c "SELECT * FROM services;"
```

---

## Archivos Incluidos

- **`salon.sh`** - Script interactivo en Bash para programación de citas
- **`salon.sql`** - Volcado completo de la base de datos
- **`examples.txt`** - Salida de ejemplo (referencia)

---

## Licencia
Este proyecto es parte de la Certificación de Base de Datos Relacional de freeCodeCamp.

## Autor
Creado como parte del currículo de freeCodeCamp.
