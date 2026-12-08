# Компонентна діаграма підсистеми оплати чека (`UC-10`)

```mermaid
flowchart TB
    Guest(["Гість"])
    Waiter(["Офіціант"])

    subgraph External["Зовнішні інтеграції"]
        Expirenza["Expirenza<br/>(Payment Gateway)"]
        PRRO["ПРРО<br/>(External Fiscal API)"]
    end

    subgraph SystemBoundary["Ресторанна система (System Boundary)"]
        direction TB

        subgraph UI["UI Layer"]
            GuestUI["GuestPaymentUI<br/>(Веб-оплата QR)"]
            WaiterUI["WaiterPosUI<br/>(POS-термінал)"]
        end

        IWebhook(["«provided» IPaymentWebhook"])
        IPayCmd(["«provided» IPaymentCommand"])

        subgraph API["API / Backend Layer"]
            ApiCtrl["PaymentApiController"]
        end

        subgraph Services["Services Layer"]
            PaySvc["PaymentOrchestratorService"]
            FiscalSvc["FiscalizationService"]
            CheckSvc["CheckAndTableService"]
            NotifSvc["NotificationService"]
        end

        IPrro(["«required» IPrroGateway"])

        subgraph DataAccess["Data Access Layer"]
            CheckRepo["CheckRepository<br/>«provided» ICheckRepo"]
            TableRepo["TableRepository<br/>«provided» ITableRepo"]
        end

        subgraph DB["Database Layer"]
            PgDB[("RestaurantDB<br/>(CHECK, TABLE)")]
        end
    end

    Guest --> GuestUI
    Waiter --> WaiterUI

    GuestUI -.->|"«required» payByQr"| Expirenza
    Expirenza -.->|"sendPaymentWebhook"| IWebhook
    IWebhook --- ApiCtrl

    WaiterUI -.->|"«required» confirmPayment"| IPayCmd
    IPayCmd --- ApiCtrl

    ApiCtrl -->|"«required» IPaymentProcess"| PaySvc
    PaySvc -->|"«required» IFiscalization"| FiscalSvc
    PaySvc -->|"«required» ICheckManagement"| CheckSvc
    PaySvc -->|"«required» INotification"| NotifSvc

    FiscalSvc -.-> IPrro
    IPrro -->|"registerReceipt"| PRRO

    CheckSvc -->|"«required» ICheckRepo"| CheckRepo
    CheckSvc -->|"«required» ITableRepo"| TableRepo

    CheckRepo -->|"SQL: CHECK"| PgDB
    TableRepo -->|"SQL: TABLE"| PgDB

    NotifSvc -.->|"showPaymentResult"| GuestUI
    NotifSvc -.->|"notifyWaiter / printFiscalReceipt"| WaiterUI
```
