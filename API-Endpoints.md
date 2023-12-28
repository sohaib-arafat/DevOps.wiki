### `/profile`  Endpoint
#### Authentication Requirement:
All endpoints, except for login and register, require the Bearer Auth Token to be included in the Authorization header of the request.

The profile endpoint includes the following sub-endpoints and methods:

- `POST /profile/register` - Register new account
  - Request Body:
    ```json
    {
      "first_name": "String",
      "last_name": "String",
      "email": "String",
      "password": "String",
      "profession": "String (Optional)"
    }
    ```
  - Responses:
    - If the email already exists, the response will be:
      ```
      Email already exists
      ```
    - If the registration is successful, the response will be:
      ```
      Registration successful. You can now proceed.
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `POST /profile/login` - User login
  - Request Body:
    ```json
    {
      "email": "String",
      "password": "String"
    }
    ```
  - Responses:
    - If the email or password is incorrect, the response will be:
      ```
      Incorrect email or password
      ```
    - If the user doesn't exist, the response will be:
      ```
      User doesn't exist
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
    - Successful response containing a bearer authentication token:
      ```
      Bearer Authentication Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
      ```

- `PATCH /profile/update` - Update profile
  - Request Body:
    ```json
    {
      "new_first_name": "String (Optional)",
      "new_last_name": "String (Optional)",
      "new_profession": "String (Optional)",
      "new_concerns": ["String"] (Optional)
    }
    ```
    - At least one field must be present in the request body.
  - Responses:
    - If the update is successful, the response will be:
      ```
      Profile and concerns updated successfully
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```


- `PATCH /profile/update_password` - Update password
  - Request Body:
    ```json
    {
      "current_password": "currentPassword",
      "new_password": "newPassword"
    }
    ```
  - Responses:
    - If the password update is successful, the response will be:
      ```
      Password updated successfully
      ```
    - If the current password is incorrect, the response will be:
      ```
      Current password is incorrect
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```


- `POST /profile/add_concern/:concern` - Add concern
  - Responses:
    - If the concern does not exist in the database, the response will be:
      ```
      Concern does not exist in the database. Please add the concern to the database first or check if it exists under another name.
      ```
    - If the concern already exists for the user, the response will be:
      ```
      Concern already exists for the user
      ```
    - If the concern is added successfully, the response will be:
      ```
      Concern added successfully
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `DELETE /profile/delete` - Delete user profile
  - Responses:
    - If the user profile is deleted successfully, the response will be:
      ```
      User profile deleted successfully
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `GET /scoreboard` - Get useres with the highest points scoreboard
  - Responses:
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
    - If successful, it will return a response similar to this:
      ```
      [
        {
          "FirstName": "Sohaib",
          "LastName": "Arafat",
          "Email": "sohaib.arafat@outlook.com",
          "Profession": "Student",
          "Score": 48,
          "Concerns": ["forest fire"]
        }
      ]
      ```


- `GET /profile/:email` - Get user profile by email
  - Responses:
    - If the user profile is found, the response will be similar to this:
      ```
      {
        "FirstName": "Sohaib",
        "LastName": "Arafat",
        "Email": "sohaib.arafat@outlook.com",
        "Profession": "Student",
        "Concerns": ["forest fire"]
      }
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `GET /profile/concern/:concern` - Get profiles by concern
  - Responses:
    - If profiles with the concern are found, the response will be similar to this:
      ```
      [
        {
          "FirstName": "Sohaib",
          "LastName": "Arafat",
          "Email": "sohaib.arafat@outlook.com",
          "Profession": "Student",
          "Concerns": ["forest fire"]
        }
      ]
      ```
    - If no profiles with the concern are found, the response will be:
      ```
      No profiles found with the specified concern
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

### `/concerns`  Endpoint
#### Authentication Requirement:
All endpoints require the Bearer Auth Token to be included in the Authorization header of the request.

The concerns endpoint includes the following sub-endpoints and methods:
- `POST /concerns/add/:concern` - Add a new concern
  - Responses:
    - If the concern is added successfully, the response will be:
      ```
      Concern added successfully
      ```
    - If the concern already exists, the response will be:
      ```
      Concern already exists the name "example"
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
- `GET /concerns` - Get all concerns
  - Responses:
    - If the concerns are retrieved successfully, the response will be similar to this:
      ```
      [
        {
          "Concern": "forest fires"
        }
      ]
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

### `/alerts` Endpoint
#### Authentication Requirement:
All endpoints require the Bearer Auth Token to be included in the Authorization header of the request.

The alerts endpoint includes the following sub-endpoints and methods:
-`POST /alerts/set - Set a new alert`
   - Request Body:
     - Example for type "data":
       ```json
       {
         "type": "data",
         "trigger": "numeric",
         "value": 50,
         "operation": ">",
         "identifier": "CO2 sensor",
         "name": "forest fire"
       }
       ```
     - Example for type "report":
       ```json
       {
         "type": "report",
         "trigger": "text",
         "value": "emergency",
         "name": "emergency alert"
       }
       ```
   - Responses:
     - If the alert is set successfully, the response will be:
       ```
       Alert set successfully
       ```
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
### `/uploads` Endpoint
#### Authentication Requirement:
All endpoints require the Bearer Auth Token to be included in the Authorization header of the request.

The `/uploads` endpoint includes the following sub-endpoints and methods:


