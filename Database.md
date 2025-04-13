# Database schema

### Entities
- **Airplanes** (model, capacity)
- **Airports** (unique code, name, city and country)
- **Flights** (unites information about departure and arrival places and dates)
- **Users** (authenticated users if the application)
- **Passengers** (owners of tickets bought for certain flights, can be added by authenticated users)
- **Pricing rules** (includes options of class or luggage availability)
- **Payments** (activates the ticket, can be payed by authenticated user)
- **Tickets** (unites information about passenger, flight and payment) 

![image](https://github.com/user-attachments/assets/90381143-8f8f-449d-8baa-23315afb1895)

## Tables

### Airplanes  
<img src="https://github.com/user-attachments/assets/12bd43b6-a35a-4a74-9b17-54f9badaa3b2" width="400"/>

### Airports  
<img src="https://github.com/user-attachments/assets/bf0413da-d91d-4106-b451-3078a27c9ce1" width="400"/>

### Flights  
<img src="https://github.com/user-attachments/assets/70b1af27-18d2-4155-961c-0155e74972b9" width="400"/>

### Users  
<img src="https://github.com/user-attachments/assets/d2c3c643-a89d-4178-ba40-54c21bec6447" width="400"/>

### Passengers  
<img src="https://github.com/user-attachments/assets/d8b1c6a1-c425-4274-a92c-6791e9043fa0" width="400"/>

### Pricing rules  
<img src="https://github.com/user-attachments/assets/4364ca37-65f2-4a17-8f34-11edc4f42c1b" width="400"/>

### Payments  
<img src="https://github.com/user-attachments/assets/e6d3145e-3514-4779-bad2-02e7b77d34fb" width="400"/>

### Tickets  
<img src="https://github.com/user-attachments/assets/1aa41627-7a45-48e9-b89a-7a0bffc89b7c" width="400"/>

## Relationships

`Airplanes` -> one to one -> `Flights`

`Airports` -> one to one -> `Flights`

`Flights` -> one to many -> `Tickets`

`Tickets` -> many to one -> `Payments`

`Tickets` -> one to one -> `Passengers`

`Tickets` -> many to one -> `Pricing rules`

`Payments` -> many to one -> `Users`
