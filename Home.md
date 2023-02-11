Welcome to the goCompany wiki!

GoCompany is web application.

Backend consists of:
1. REST Middleware (gorilla/mux)
2. Postgres DB (gorm)
3. Payload validator using validator10
4. JWT Authenticator 
5. Kafka event publishing mechanism.
6. TestSuit 


Pre-Requisites:

1. Go 1.16 or newer 
2. Postgres DB(with role user/user)
3. Kafka producer with topic: go-company


Bootstrap infrastructure and run application
1. start server: 
 go run main.go


After starting server RESTful API server will be running at http://127.0.0.1:8083. It provides the following endpoints:

Company related APIs:
* GET /company/?name=company1         returns a detailed company object (takes query param)
* POST /company                       creates a new company (need to pass request body payload)
* PATCH /company                      updates an existing company( need to pass request body payload)
* DELETE /company/?name=company1      deletes a company (takes query param)

* JWT Auth API:
GET /getJWT                         returns JWT token( takes the Access token in the header)

For POST,PUT,Delete request excepts JWT token in the header, else request will be considered as un-authorised.




