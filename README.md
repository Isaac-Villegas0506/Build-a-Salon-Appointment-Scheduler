# Salon Appointment Scheduler

[🇪🇸 Leer en Español](./README.es.md) | [🇬🇧 Read in English](#english-version)

---

## ⚠️ IMPORTANT - READ FIRST

### 📋 **All Commands Are Copy-Paste Ready!**
Every command in this tutorial is designed to be **copied and pasted directly** into your terminal. No modifications needed!

### 🔄 **Having Issues? Start Fresh!**
If you're experiencing problems with an existing project:

1. **Delete your old database:**
   ```bash
   psql --username=freecodecamp --dbname=postgres -c "DROP DATABASE IF EXISTS salon;"
   ```

2. **Delete old project files:**
   ```bash
   rm -rf salon.sh salon.sql
   ```

3. **Follow this tutorial from the beginning** - All commands are ready to copy and paste!

---

## English Version

### Project Overview
This project creates an interactive Bash program that uses PostgreSQL to track customers and appointments for a salon.

### Prerequisites
- PostgreSQL installed
- Access to `psql` terminal
- Basic knowledge of SQL and Bash scripting

---

## Complete Step-by-Step Tutorial

### Step 1: Create the Database

Connect to PostgreSQL:
```bash
psql --username=freecodecamp --dbname=postgres
```

Inside the PostgreSQL prompt, execute:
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

### Step 2: Create the Salon Script

Create the `salon.sh` file:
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

### Step 3: Set File Permissions

Make the script executable:
```bash
chmod +x salon.sh
```

---

### Step 4: Test the Script

Run the script:
```bash
./salon.sh
```

**Test 1 (New Customer):**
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

**Test 2 (Existing Customer):**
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

### Step 5: Create Database Dump

Generate the SQL dump file:
```bash
pg_dump -cC --inserts -U freecodecamp salon > salon.sql
```

---

### Step 6: Verify Your Files

Check that you have both required files:
```bash
ls -la salon.sh salon.sql
```

You should see:
- ✅ `salon.sh` - Interactive appointment scheduler script
- ✅ `salon.sql` - Database dump file

---

## Database Verification

To verify the data was inserted correctly:

```bash
psql --username=freecodecamp --dbname=salon
```

Inside PostgreSQL:
```sql
-- Check services (should be 5)
SELECT * FROM services;

-- Check customers
SELECT * FROM customers;

-- Check appointments
SELECT * FROM appointments;

-- Exit
\q
```

---

## Expected Behavior

1. **Display Services**: Shows numbered list of 5 services
2. **Invalid Service**: Re-displays menu with error message
3. **New Customer**: Asks for name and phone, saves to database
4. **Existing Customer**: Recognizes phone number, uses saved name
5. **Appointment Confirmation**: Displays formatted confirmation message
6. **Script Completion**: Script finishes after each appointment

---

## Troubleshooting

### Script won't run
Make sure you gave it executable permissions:
```bash
chmod +x salon.sh
```

### Database doesn't exist
Verify the database was created:
```bash
psql --username=freecodecamp --dbname=postgres -c "\l"
```

### Services not showing
Check that services were inserted:
```bash
psql --username=freecodecamp --dbname=salon -c "SELECT * FROM services;"
```

---

## Files Included

- **`salon.sh`** - Interactive Bash script for appointment scheduling
- **`salon.sql`** - Complete database dump
- **`examples.txt`** - Example output (reference)

---

## License
This project is part of the freeCodeCamp Relational Database Certification.

## Author
Created as part of the freeCodeCamp curriculum.
