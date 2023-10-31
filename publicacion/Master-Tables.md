These endpoints return information about the types of data that can make up the event.

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Individual"
      },
      {
          "id": 2,
          "name": "Group"
      }
  ]
  ```

#### Device Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Returns list of elements (id, name)
  
  ```json
  ```json
  [
      {
          "id": 1,
          "name": "Baliza"
      },
      {
          "id": 2,
          "name": "App"
      }
  ]
  ```

#### Event Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 2,
          "name": "Activado"
      },
      {
          "id": 3,
          "name": "Apagado"
      }
  ]
  ```

# 
