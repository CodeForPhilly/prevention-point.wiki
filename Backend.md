# API Endpoints

`GET` `/frontdesk/participants/`
   - purpose: find potential participants
   - filter by first/last/dob/4ssn
   - return `{ participants: [<participant>} }`

`GET` `/frontdesk/queue/`
   - purpose: show the queue for services being offered
   - return `{ services: {  service: [ service_event ]  }` 

`POST` `/frontdesk/visits/`
   - purpose: participant check-in
   - for each service to be rendered, a service event is created.
   - each service event has a service, and a program through the service
   - return `{ created: true, visit_id: 1 }`