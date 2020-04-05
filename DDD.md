# DDD構成

## 目的

- レイヤの役割を明確化し、何をどこに書くべきか開発メンバにわかるようにする
- 疎結合なモジュールに分割されることで、テスタビリティに優れた構成にする

## ディレクトリ構成

### ■エントリポイント（GraphQL）


### ■マイクローサビス（gRPC）

```
./
├── account
│   ├── Dockerfile
│   ├── application
│   │   └── usecase
│   │       └── user_usecase.go
│   │       └── company_usecase.go
│   ├── constant
│   │   └── mysql.go
│   ├── domain
│   │   ├── model
│   │   │   └── user.go
│   │   │   └── company.go
│   │   ├── repository
│   │   │   └── user_repository.go
│   │   │   └── company_repository.go
│   │   ├── service
│   │   │   └── user_service.go
│   │   │   └── company_service.go
│   │   └── valueobject
│   │       └── grpc
│   │           ├── request
│   │           │   └── user_request.go
│   │           │   └── company_request.go
│   │           └── response
│   │               └── user_response.go
│   │               └── company_response.go
│   ├── infrastructure
│   │   └── persistence
│   │       └── mysql
│   │           └── user_repository.go
│   │           └── company_repository.go
│   ├── interfaces
│   │   └── handler
│   │       └── user_handler.go
│   │       └── company_handler.go
│   ├── main.go
│   ├── registry
│   │   ├── container
│   │   │   ├── container.go
│   │   │   ├── mysql_container.go
│   │   │   ├── repository_container.go
│   │   │   ├── service_container.go
│   │   │   └── usecase_container.go
│   │   ├── handler_registry.go
│   │   └── registry.go
...
proto
└── account
    ├── user.proto
    ├── company.proto
    ├── github.com
    │   └── mwitkow
    │       └── go-proto-validators
    │           └── validator.proto
    └── go
        ├── user.pb.go
        ├── company.pb.go
        └── user.validator.pb.go
```

## レイヤー構成

### ■AccountService

|rpc |handler  |usecase  |service  |repository  |mysql   |
|---|---|---|---|---|---|
|user|CreateUser  |CreateUser  |CreateUser  |InsertUser   |Insert   |
|user|ModifyUser  |ModifyUser  |ModifyUser  |UpdateUser   |Update   |
|user|VerifyUser  |VerifyUser  |VerifyUser  |FindUser   |Select   |
|user|DeleteUser  |DeleteUser  |DeleteUser  |DeleteUserById   |Delete   |
|company|CreateCompany  |CreateCompany  |CreateCompany  |InsertCompany   |Insert   |
|company|ModifyCompany  |ModifyCompany  |ModifyCompany  |UpdateCompany   |Update   |
|company|FindCompany  |FindCompany  |FindCompany  |FindCompanyById   |Select   |
|company|DeleteCompany  |DeleteCompany  |DeleteCompany  |DeleteCompanyById   |Delete   |
