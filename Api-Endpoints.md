This section should detail all available endpoints, their methods, parameters, and examples.

**Content for the API Endpoints Page:**

```markdown
# API Endpoints

## Athletes

- **List all athletes**
  - **GET** `/api/athletes`
- **Create a new athlete**
  - **POST** `/api/athletes`
  - **Body**:
    ```json
    {
      "name": "Athlete Name"
    }
    ```
- **Get a specific athlete**
  - **GET** `/api/athletes/{id}`
- **Update a specific athlete**
  - **PUT** `/api/athletes/{id}`
  - **Body**:
    ```json
    {
      "name": "Updated Athlete Name"
    }
    ```
- **Delete a specific athlete**
  - **DELETE** `/api/athletes/{id}`

## Movements

- **List all movements**
  - **GET** `/api/movements`
- **Create a new movement**
  - **POST** `/api/movements`
  - **Body**:
    ```json
    {
      "name": "Movement Name"
    }
    ```
- **Get a specific movement**
  - **GET** `/api/movements/{id}`
- **Update a specific movement**
  - **PUT** `/api/movements/{id}`
  - **Body**:
    ```json
    {
      "name": "Updated Movement Name"
    }
    ```
- **Delete a specific movement**
  - **DELETE** `/api/movements/{id}`

## Personal Records

- **List all personal records**
  - **GET** `/api/personal_records`
- **Create a new personal record**
  - **POST** `/api/personal_records`
  - **Body**:
    ```json
    {
      "athlete_id": 1,
      "movement_id": 1,
      "value": 150,
      "date": "2024-06-13"
    }
    ```
- **Get a specific personal record**
  - **GET** `/api/personal_records/{id}`
- **Update a specific personal record**
  - **PUT** `/api/personal_records/{id}`
  - **Body**:
    ```json
    {
      "athlete_id": 1,
      "movement_id": 1,
      "value": 160,
      "date": "2024-06-14"
    }
    ```
- **Delete a specific personal record**
  - **DELETE** `/api/personal_records/{id}`

## Ranking

- **Get ranking for a specific movement**
  - **GET** `/api/ranking/{movementId}`