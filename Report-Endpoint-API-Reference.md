
# Report
| Method         	          | Endpoint  		| Verb 		| Description                                 |
|---------------------------------|---------------------|---------------|---------------------------------------------|
| [CreateReport](#createreport)	  | `/report`           | POST  	| Creates a new report.                       |
| [ModifyReport](#modifyreport)   | `/report/:uid`      | PUT           | Modifies an existing report.                |
| [DeleteReport](#deletereport)   | `/report/:uid`      | DELETE        | Deletes a report.                           |
| [GetReportById](#getreportbyid) | `/report/:uid`      | GET           | Gets a specific report.                     | 
| [GetReports](#getreports)       | `/report`           | GET           | Gets reports satisfying search parameters.  |

# More Info
## CreateReport
Creates a new report.
-   **Endpoint**: `/report`
-   **Verb**: POST
-   **Request**:

    ```json
    {
      "example" : "request"
    }
    ```
-   **Response**:

    STATUS 200 - EXAMPLE RESPONSE DESCRIPTION
    ```json
    {
      "example" : "response"
    }
    ```


## ModifyReport
Modifies an existing report.
-   **Endpoint**: `/report/:uid`
-   **Verb**: PUT
-   **Request**:
-   **Response**:

## DeleteReport
Deletes a report.
-   **Endpoint**: `/report/:uid`
-   **Verb**: DELETE
-   **Request**:
-   **Response**:

## GetReportById
Gets a report with a specific ID.
-   **Endpoint**: `/report/:uid`
-   **Verb**: GET
-   **Request**:
-   **Response**:

## GetReports
Gets all reports satisfying the query parameters.
-   **Endpoint**: `/report`
-   **Verb**: GET
-   **Request**:
-   **Response**: