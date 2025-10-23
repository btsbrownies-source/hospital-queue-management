flowchart TD
    Start[Start Application]
    Start --> Auth{Authenticated?}
    Auth -->|No| Login[Login Screen]
    Login --> AuthCheck{Credentials Valid?}
    AuthCheck -->|No| LoginFail[Display Authentication Error]
    LoginFail --> Login
    AuthCheck -->|Yes| Dashboard[Dashboard]
    Auth -->|Yes| Dashboard
    Dashboard --> RoleCheck{Determine User Role}
    RoleCheck -->|Patient| PatientFlow[Join Queue]
    RoleCheck -->|Doctor| DoctorPanel[Doctor Control Panel]
    RoleCheck -->|Cashier| CashierPanel[Cashier Interface]
    RoleCheck -->|Pharmacy| PharmacyPanel[Pharmacy Interface]
    RoleCheck -->|Admin| AdminPanel[Admin Dashboard]
    PatientFlow --> Ticket[Display Ticket Confirmation]
    DoctorPanel --> CallNextPatient[Call Next Patient]
    CallNextPatient --> Broadcast[Broadcast Real-time Update]
    Broadcast --> DisplayBoard[Update Main Display Board]
    CashierPanel --> ProcessPayment[Process Payment]
    ProcessPayment --> Broadcast
    PharmacyPanel --> DispenseMedication[Dispense Medication]
    DispenseMedication --> Broadcast
    AdminPanel --> ManageRooms[Manage Rooms and Assignments]
    ManageRooms --> AdminPanel