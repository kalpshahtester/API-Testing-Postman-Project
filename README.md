# Postman API Testing — Practice Project

A training / practice project demonstrating REST API requests, authentication headers, category management and test-case documentation in Postman. This is **not** an employment or client project.

## Scope

| Scenario | HTTP method | Endpoint |
| --- | --- | --- |
| User registration | POST | `/userreg` |
| User login | POST | `/userlogin` |
| Admin token request | POST | `/alogin` |
| Add category | POST | `/addcategory` |
| List categories | GET | `/category` |
| Delete category | GET | `/deletecat` |

The example collection currently targets a third-party practice API. Test only with permission, use dummy accounts, and do **not** run destructive requests against real data.

## Explore the evidence

- [Importable Postman collection](./Postman-Collection/Module-10-API-Testing.postman_collection.json)
- [Documented test cases and expected results](./Documentation/API-Test-Cases.md)
- [Spreadsheet test cases](./Documentation/API_Test_Cases.xlsx)
- [Sample execution screenshots](./Screenshots/)

**Execution evidence:** The included screenshots show examples captured during training; they are not proof of current API availability or a live automated test pass.

## Running locally

1. Open Postman and import the JSON collection linked above.
2. Create a **private local environment** for the collection.
3. Supply values for `test_user_email`, `test_user_password`, `admin_email`, `admin_password` and `admin_auth_token`. Do not commit actual values.
4. Send permitted authentication requests first, then manually assign a freshly issued token to `admin_auth_token` in your private Postman environment.
5. Review each response's status, body, error handling and relevant assertions. Compare with the [test cases](./Documentation/API-Test-Cases.md).
6. For safe cleanup, avoid hard-coded category IDs and confirm the intended test record before a delete request.

### Security note

Previously committed practice authentication values and a token have been removed from the **current** collection. Git history may still contain earlier values, and screenshots must be reviewed before sharing. Any token that was actually active should be **revoked or rotated at its issuing service**; changing GitHub files alone does not invalidate credentials. No private Postman environment file or credentials should be committed.

## Tools

Postman · REST APIs · HTTP methods · JSON · status-code and response validation · GitHub documentation.

[Portfolio](https://kalpshahtester.github.io/) · [GitHub profile](https://github.com/kalpshahtester)
