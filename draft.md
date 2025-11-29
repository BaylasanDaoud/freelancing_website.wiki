```mermaid

sequenceDiagram
    autonumber

    box Client Layer
        participant Client
    end

    box Proxy Layer
        participant ProxyController as Proxy Controller
        participant ProxyService as Proxy Service
        participant AuthService as Auth Service
        participant Router
    end

    box Object Layer
        participant ObjectService as Object Service
    end

    box External API
        participant APIClient as API Client
    end

    Client->>ProxyController: 1. Request

    activate ProxyController
    alt Config invalid
        ProxyController-->>Client: 400 response
    else Config valid
        ProxyController->>ProxyService: 2. Request
    deactivate ProxyController

    ProxyService->>AuthService: 3. Request (auth)

    alt Credentials invalid 
        AuthService-->>ProxyService: 4. Invalid Request
        ProxyService -->> ProxyController: 5. Invalid Request
        ProxyController-->> Client: 6. 400 response
    else Credentials valid
    AuthService-->>ProxyService: 4. token
end
    ProxyService->>Router: 5. Route string + token
    Router->>ObjectService: 6. Request

    activate ObjectService
    Note right of ObjectService: Process request
    ObjectService->>APIClient: 7. Call convenient API
    deactivate ObjectService

    APIClient-->>ObjectService: 8. Raw response

    activate ObjectService
    Note right of ObjectService: Apply transformations
    ObjectService-->>Router: 9. Transformed response
    deactivate ObjectService

    Router-->>ProxyService: 10. Response
    ProxyService-->>ProxyController: 11. Response
    ProxyController-->>Client: 12. 200 response
end

```