```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: customer confirms booking
    PENDING_PAYMENT --> RESERVED: Stripe confirms payment
    PENDING_PAYMENT --> EXPIRED: payment expires 
    RESERVED --> CHECKED_OUT: staff verifies at pickup
    RESERVED --> NO_SHOW: customer does not show up
    RESERVED --> CANCELLED: customer cancels before checkout
    CHECKED_OUT --> RETURNED: customer returns the vehicle
    RETURNED --> PAYMENT_DUE: charges not yet paid
    RETURNED --> SETTLED: no fees charged
    PAYMENT_DUE --> SETTLED: all charges paid
    SETTLED --> [*]
    EXPIRED --> [*]
    NO_SHOW --> [*]
    CANCELLED --> [*]
```