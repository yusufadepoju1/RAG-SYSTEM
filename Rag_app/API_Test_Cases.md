# API TEST CASES

## Endpoint

POST /upload

### Positive Tests

* Upload valid PDF
* Upload valid TXT
* Upload multiple documents
* Upload product catalogue
* Upload FAQ document

### Negative Tests

* Missing file
* Empty request
* DOCX
* XLSX
* PNG
* ZIP
* Corrupted PDF
* Password protected PDF

### Expected Responses

200 OK

400 Bad Request

---

## Endpoint

POST /chat

### Positive Tests

* Ask valid question
* Ask product comparison
* Ask warranty question
* Ask return policy
* Ask shipping policy

### Negative Tests

* Empty question
* Missing JSON body
* Invalid JSON
* No uploaded documents
* Very long question

### Expected Responses

200 OK

400 Bad Request

Graceful JSON error message

---

## Endpoint

GET /

Expected

Homepage loads successfully.

HTTP Status

200 OK

---

## Endpoint

GET /upload

Expected

Upload page displayed.

HTTP Status

200 OK

---

## Endpoint

GET /chat

Expected

Chat interface displayed.

HTTP Status

200 OK