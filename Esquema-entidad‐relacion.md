
roles (
  id INT PK
  name VARCHAR(50)
)

users (
  id INT PK
  name VARCHAR(100)
  email VARCHAR(100) UNIQUE
  password VARCHAR(255)
  role_id INT FK
  created_at
  updated_at
)

vehicles (
  id INT PK
  user_id INT FK
  brand VARCHAR(50)
  model VARCHAR(50)
  license_plate VARCHAR(20)
  year INT
)

services (
  id INT PK
  name VARCHAR(100)
  description TEXT
  price DECIMAL(8,2)
  duration INT
)

appointments (
  id INT PK
  vehicle_id INT FK
  service_id INT FK
  appointment_date DATETIME
  status VARCHAR(30)
  notes TEXT
) 

