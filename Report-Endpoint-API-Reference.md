
# Report
| Method         	          | Endpoint  		| Verb 		| Description                                 |
|---------------------------------|---------------------|---------------|---------------------------------------------|
| [CreateReport](#createreport)	  | `/report`           | POST  	| Creates a new report.                       |
| [ModifyReport](#modifyreport)   | `/report/:uid`      | PUT           | Modifies an existing report.                |
| [DeleteReport](#deletereport)   | `/report/:uid`      | DELETE        | Deletes a report.                           |
| [GetReportById](#getreportbyid) | `/report/:uid`      | GET           | Gets a specific report.                     | 
| [GetAllReports](#getallreports) | `/report`           | GET           | Gets all reports.                           |                    

# More Info
## CreateReport
Creates a new report.
-   **Endpoint**: `/report`
-   **Verb**: POST
-   **Request**:

    For event reports:

    ```json
    {
      "type" : ENUM/STRING,
      "student" : USER-UID,
      "event" : EVENT-UID,
    }
    ```

    For other reports:

    ```json
    {
      "type" : ENUM/STRING,
      "student" : USER-UID,
      "category" : ENUM/STRING,
      "datetime" : DATE-TIME STRING,
      "location" : STRING,
      "title" : STRING,
      "description" : STRING
    }
    ```

-   **Response**:

    STATUS 201 - New report UID in the Location header.


## ModifyReport
Modifies the existing report associated with 'uid'.
-   **Endpoint**: `/report/:uid`
-   **Verb**: PUT
-   **Request**:

    For event reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "event" : EVENT-UID,
    }
    ```

    For other reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "category" : ENUM/STRING,
      "datetime" : DATE-TIME STRING,
      "location" : STRING,
      "title" : STRING,
      "description" : STRING
    }
    ```

-   **Response**:

    STATUS 200 - The updated object.

    For event reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "event" : EVENT-UID,
    }
    ```

    For other reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "category" : ENUM/STRING,
      "datetime" : DATE-TIME STRING,
      "location" : STRING,
      "title" : STRING,
      "description" : STRING
    }
    ```

## DeleteReport
Deletes the report associated with 'uid'.
-   **Endpoint**: `/report/:uid`
-   **Verb**: DELETE
-   **Request**:  None (just 'uid' in endpoint).
-   **Response**:

    STATUS 204 - If the report has been deleted.

    STATUS 202 - If the report will be deleted, but had not been deleted when the response was sent.

## GetReportById
Gets a report with a specific ID.
-   **Endpoint**: `/report/:uid`
-   **Verb**: GET
-   **Request**:  None (just 'uid' in endpoint).
-   **Response**:

    STATUS 200 - The report associated with 'uid'.
    
    For event reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "event" : EVENT-UID,
      "points" : NUMBER
    }
    ```

    For other reports:

    ```json
    {
      "type" : ENUM/STRING,
      "approvalStatus" : ENUM/STRING,
      "student" : USER-UID,
      "category" : ENUM/STRING,
      "datetime" : DATE-TIME STRING,
      "location" : STRING,
      "title" : STRING,
      "description" : STRING,
      "points" : NUMBER
    }
    ```

## GetAllReports
Gets all reports.
-   **Endpoint**: `/report`
-   **Verb**: GET
-   **Request**:  None (will be changed to accept query parameters in the future).
-   **Response**:

    STATUS 200 - An array with all reports to which the user has access.
    
    For event reports and other reports:

    ```json
    {
      "reports" : [{
        "type" : ENUM/STRING,
        "approvalStatus" : ENUM/STRING,
        "student" : USER-UID,
        "category" : ENUM/STRING,
        "datetime" : DATE-TIME STRING,
        "location" : STRING,
        "title" : STRING,
        "description" : STRING,
        "points" : NUMBER
      },
      {
        "type" : ENUM/STRING,
        "approvalStatus" : ENUM/STRING,
        "student" : USER-UID,
        "event" : EVENT-UID,
        "points" : NUMBER
      },
      {
        ...
      }]
    }
    ```