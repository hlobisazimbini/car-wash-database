# Car Wash Database

## The problem
A car wash needs to be able to keep track of all vehicles serviced as well as the services provided to those vehicles.

## Business rules
1. A customer may register one or many vehicles. Each vehicle belongs to one and only one customer.
2. An employee may service zero or many vehicles. A vehicle may be serviced by zero or many employees.
3. A customer may request zero or many services. A service may be requested by zero or many customers. Each request is for one vehicle.
4. Each employee has at most one manager. A manager manages one or many employees.
5. A customer may receive zero or many receipts. Each receipt is issued to one and only one customer.
6. A receipt covers one or many service requests. An unpaid request has no receipt yet.

## ERD
```mermaid
erDiagram
    CUSTOMER ||--|{ VEHICLE : registers
    CUSTOMER {
        int Customer_ID PK
        string First_Name
        string Last_Name
        string Phone_Number
        string Email
        string Address
    }
    VEHICLE {
        string Registration_No PK
        string Vehicle_Type
        string Brand
        string Model
        int Customer_ID FK
    }
        SERVICE {
        int Service_ID PK
        string Service_Type
        decimal Price
    }
    CUSTOMER_SERVICE {
        int Customer_Service_ID PK
        date Request_Date
        string Status
        string Service_Desc
        string Remarks
        string Registration_No FK
        int Service_ID FK
       int Invoice_No FK
    }
        VEHICLE ||--o{ CUSTOMER_SERVICE : "receives"
        SERVICE ||--o{ CUSTOMER_SERVICE : "appears"
            EMPLOYEE {
        int Employee_ID PK
        string First_Name
        string Last_Name
        string Job_Desc
        int Manager_ID FK
    }
    SERVICE_VEHICLE {
        int Service_Vehicle_ID PK
        int Employee_ID FK
        int Customer_Service_ID FK
        int Duration_Minutes
        string Notes
    }
        EMPLOYEE ||--o{ SERVICE_VEHICLE : "performs"
    CUSTOMER_SERVICE ||--o{ SERVICE_VEHICLE : "is assigned"
    EMPLOYEE |o--o{ EMPLOYEE : "manages"
        RECEIPT {
        int Invoice_No PK
        datetime Transaction_Date
        decimal Total_Amount
        int Customer_ID FK
    }
        CUSTOMER ||--o{ RECEIPT : "receives"
    RECEIPT |o--|{ CUSTOMER_SERVICE : "covers"
```
## Use case diagram
![Car wash use case diagram](diagrams/use-case-diagram.png)
## Data flow diagrams

### Level 0 (context diagram)
![Car wash level 0 DFD](diagrams/dfd-level-0.png)
### Level 1
![Car wash level 1 DFD](diagrams/dfd-level-1.png)

## Credits
This started as a group project for Information Systems 2.2, completed with P.K Lesupi,	M.L Mano,	O.L Mashele, L.B Mkhwanazi,	P.T Mnisi, S Ntshalintshali, L.V Tshabalala, M Tshoane
. I've since revised the business rules.
