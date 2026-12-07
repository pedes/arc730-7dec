# Making a Payment with API-Led Connectivity

API-led connectivity organizes integrations into three layers:

- **Experience API**: tailors data and security for a specific channel (mobile app, web).
- **Process API**: orchestrates business logic across multiple systems.
- **System API**: exposes a single backend system (accounts, payment gateway, ledger).

## Mermaid Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant App as Mobile App
    participant EXP as Payment Experience API
    participant PRC as Payment Process API
    participant ACC as Accounts System API
    participant PGW as Payment Gateway System API
    participant LED as Ledger System API
    participant NOT as Notification System API

    Customer->>App: Enter amount and confirm payment
    App->>EXP: POST /payments (OAuth token)
    EXP->>EXP: Validate token, apply rate limit
    EXP->>PRC: POST /payments (channel-neutral payload)

    PRC->>ACC: GET /accounts/{id}/balance
    ACC-->>PRC: Account status and available balance

    alt Insufficient funds or inactive account
        PRC-->>EXP: 422 Payment rejected
        EXP-->>App: Error (mapped to channel format)
        App-->>Customer: Show failure message
    else Account is valid
        PRC->>PGW: POST /charges
        PGW-->>PRC: Authorization result

        alt Payment authorized
            PRC->>LED: POST /transactions (record debit/credit)
            LED-->>PRC: Transaction ID
            PRC-)NOT: POST /notifications (async)
            PRC-->>EXP: 201 Payment confirmed
            EXP-->>App: Receipt (channel-specific format)
            App-->>Customer: Show confirmation
        else Payment declined
            PRC-->>EXP: 402 Payment declined
            EXP-->>App: Error (mapped to channel format)
            App-->>Customer: Show decline reason
        end
    end
```

## Notes

- **Experience API** handles authentication, throttling, and response shaping for the channel only. It has no business logic.
- **Process API** owns the payment orchestration: balance check, authorization, ledger posting, and notification. It is reusable by other channels, such as a web portal or partner API.
- **System APIs** each wrap one backend, so a backend can be replaced without changing the layers above.
- The notification call uses an async arrow (`-)`) because it is fire-and-forget and doesn't block the response.
- Retries, compensation (reversing a charge if the ledger post fails), and idempotency keys are left out to keep the diagram simple.
