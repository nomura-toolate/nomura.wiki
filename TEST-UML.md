```uml
@startuml
App -> Server : `POST /start`
Server -> WOServer : `POST /start`
WOServer --> Server
Server -> FServer : `POST /create`
FServer --> Server
Server -> Server : `@shared_task("スタート待ち")`
Server --> App

@enduml
```