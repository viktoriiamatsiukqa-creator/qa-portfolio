# QA Portfolio

Manual testing practice projects.

## Checklists
- [Foxtrot online store: user flow](checklists/Foxtrot_Test_Checklist_.pdf)
  - 24 checks: 22 passed, 2 failed.
  - Found: pagination defect in search results.
- [Netflix payment form: input validation](checklists/Netflix_Payment_Checklist.pdf)
  - 26 checks: 23 passed, 3 failed.
  - Found: defects in card number, expiration date and CVV fields.
- [Registration form: field validation](checklists/Registration_Form_Checklist.pdf)
  - 40 checks: First name, Last name, Username, Password, Repeat password.
  - Status: not executed yet.
    
### API
- [Swagger Petstore: User endpoints](checklists/Petstore_User_API_Checklist.pdf)
  - 33 checks: 24 passed, 9 failed.
  - Endpoints: POST /user, GET /user/{username}, GET /user/login.
  - Found: no authorization required, no type validation for username, login accepts invalid credentials.
  - Note: Petstore is a demo API, so some of this behavior is expected.
