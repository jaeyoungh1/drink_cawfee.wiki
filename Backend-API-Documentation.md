🚧🚧 This section is still under construction. 🚧🚧
## User Authentication/Authorization
### All endpoints that require authentication and a current user to be logged in.
- Request: Endpoints that require authentication
- Error Response: Require authentication
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Authentication required",
      "status_code": 401
    }
    ```
### All endpoints that require proper authorization and the correct user role(s) or permission(s)
- Request: endpoints that require proper authorization
- Error Response: Require proper authorization
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Forbidden",
      "status_code": 403
    }
    ```


## User
### Get the Current User
Returns the information about the current user that is logged in.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "shipping_address": "123 Test Dr",
      "city": "San Francisco",
      "zipcode": "94111",
      "curator": "true"
    }
    ```
### Log in a User
Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "shipping_address": "123 Test Dr",
      "city": "San Francisco",
      "zipcode": "94111",
      "curator": "true"
    }
    ```
* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Invalid credentials",
      "status_code": 401
    }
    ```
* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "credential": "Email is required",
        "password": "Password is required"
      }
    }
    ```
### Sign Up a User
Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "shipping_address": "123 Test Dr",
      "city": "San Francisco",
      "zipcode": "94111",
      "curator": "true"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "shipping_address": "123 Test Dr",
      "city": "San Francisco",
      "zipcode": "94111"
      "curator": "true"
    }
    ```
* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "errors": [
        "email : Email address is already in use."
      ]
    }
    ```
* Error response: User already exists with the specified username
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "errors": [
        "username : Username is already in use."
      ]
    }
    ```
* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First name is required",
        "last_name": "Last name is required"
      }
    }
    ```


## Coffee
### Get all Coffee
Returns all of the available coffee listings

- Require Authentication: False
- Request
  - Method: GET
  - URL: /api/coffee
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Coffee": [
        {
          "id": 1,
          "curator_id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
           ]
         }
       ]
    }
    ```

### Get Details of a Coffee from an id
Returns the details of a coffee specified by its id.

- Require Authentication: False
- Request
  - Method: GET
  - URL: /api/coffee/<int:coffee_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
          "id": 1,
          "curator_id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
       ]
  }
  ```
- Error Response: Couldn't find Coffee with the Specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Coffee couldn't be found.",
      "status_code": 404
    }
    ```

### Curate a Coffee
Creates and returns a new coffee listing.

- Require Authentication: True
- Require Proper Authorization: Current logged in user must have curator permissions.
- Request:
  - Method: POST
  - URL: /api/coffee
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
{
          "id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
       ]
  }
    ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
          "id": 1,
          "curator_id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
       ]
  }
    ```
- Error Response: Body Validation Error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "staus_code": 400,
      "errors": {
         "name": "Name of coffee is required.",
         "origin": "Origin information is required.",
         "wash": "Wash details are required.",
         "roast": "Roast details are required.",
         "process": "Process details are required.",
         "brand_id": "Coffee must belong to a brand",
         "inventory": "Inventory must be greater than 1",
         "price": "Price must be greater than 0",
         "whole_bean": "Whole vs ground bean info required",
         "description": "Description required"
       }
    }
    ```

### Update a coffee curation
Updates and returns an existing coffee listing.

- Require Authentication: True
- Require Proper Authorization: Curated coffee must have been added by the current logged in user.
- Request
  - Method: PUT
  - URL: /api/coffee/<int:coffee_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
          "id": 1,
          "curator_id": 1,
          "name": "Streetlevel",
          "origin": "Ethiopia",
          "process": "washed",
          "roast": "dark",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 3,
              "day": "Wed"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
       ]
  }
    ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
          "id": 1,
          "curator_id": 1,
          "name": "Streetlevel",
          "origin": "Ethiopia",
          "process": "washed",
          "roast": "dark",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 3,
              "day": "Wed"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
       ]
  }
    ```
- Error Response: Body Validation Error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "staus_code": 400,
      "errors": {
         "name": "Name of coffee is required.",
         "origin": "Origin information is required.",
         "wash": "Wash details are required.",
         "roast": "Roast details are required.",
         "process": "Process details are required.",
         "brand_id": "Coffee must belong to a brand",
         "inventory": "Inventory must be greater than 1",
         "price": "Price must be greater than 0",
         "whole_bean": "Whole vs ground bean info required",
         "description": "Description required"
       }
    }
    ```
- Error Response: Couldn't find a Coffee with the Specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Coffee couldn't be found",
      "statusCode": 404
    }
    ```


### Delete a Coffee
Deletes an existing coffee listing.

- Require Authentication: True
- Require Proper Authorization: Coffee must have been added by current logged in user.
- Request
  - Method: DELETE
  - URL: /api/coffee/<int:coffee_id>
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```
- Error Response: Couldn't find a Coffee with the Specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Coffee couldn't be found",
      "statusCode": 404
    }
    ```




## User's Cart
### Get all Coffees in Current User's Cart

Returns all the coffees added by current user to their cart.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/cart/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
      "cart": {
         "User":
            {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "email": "john.smith@gmail.com",
            "profile_pic": "profile_pic.url",
            "shipping_address": "123 Test Dr",
            "city": "San Francisco",
            "zipcode": "94111",
            "curator": "true"
            },
          "Coffee":
          [
             {
              "id": 1,
              "name": "House French Roast",
              "price": 15,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 2,
              "name": "Sermon",
              "price": 12,
              "whole_bean": true,
              "quantity": 1
             }
          ]
       }
    }
    ```

### Add a Coffee to the Cart

Adds a coffee to the current user's cart

* Require Authentication: False
* Request
  * Method: POST
  * URL: /api/cart/<int:coffee_id>/
  * Body: 
  - Body:
    ```json
    {
      "coffee_id": 3,
      "quantity": 1
    }
    ```


* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
      "cart": {
         "User":
            {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "email": "john.smith@gmail.com",
            "profile_pic": "profile_pic.url",
            "shipping_address": "123 Test Dr",
            "city": "San Francisco",
            "zipcode": "94111",
            "curator": "true"
            },
          "Coffee":
          [
             {
              "id": 1,
              "name": "House French Roast",
              "price": 15,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 2,
              "name": "Sermon",
              "price": 12,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 3,
              "name": "Forty-Six",
              "price": 18,
              "whole_bean": true,
              "quantity": 1
             }
          ]
       }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "quantity": "Quantity must be greater than 0",
      }
    }
    ```

* Error response: Couldn't find a coffee with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Coffee in the current User's Cart

Update and return a user's cart.

* Require Authentication: true
* Require proper authorization: Cart must belong to the current user
* Request
  * Method: PUT
  * URL: /api/cart/<int:coffee_id>
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "coffee_id": 3,
      "quantity": 2 
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
      "cart": {
         "User":
            {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "email": "john.smith@gmail.com",
            "profile_pic": "profile_pic.url",
            "shipping_address": "123 Test Dr",
            "city": "San Francisco",
            "zipcode": "94111",
            "curator": "true"
            },
          "Coffee":
          [
             {
              "id": 1,
              "name": "House French Roast",
              "price": 15,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 2,
              "name": "Sermon",
              "price": 12,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 3,
              "name": "Forty-Six",
              "price": 18,
              "whole_bean": true,
              "quantity": 2
             }
          ]
       }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "quantity": "Quantity must be greater than 0",
      }
    }
    ```

### Delete a Coffee from the Cart

Delete an existing coffee in the User's cart

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/cart/<int:coffee_id>
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "status_code": 200
    }
    ```

* Error response: Couldn't find a Coffee with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found",
      "status_code": 404
    }
    ```

### Checkout Coffee in Cart

Checkouts the User's Cart

* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/cart/
  * Body: 
   ```json
      {
      "cart": {
         "User":
            {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "email": "john.smith@gmail.com",
            "profile_pic": "profile_pic.url",
            "shipping_address": "123 Test Dr",
            "city": "San Francisco",
            "zipcode": "94111",
            "curator": "true"
            },
          "Coffee":
          [
             {
              "id": 1,
              "name": "House French Roast",
              "price": 15,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 2,
              "name": "Sermon",
              "price": 12,
              "whole_bean": true,
              "quantity": 1
             },
             {
              "id": 3,
              "name": "Forty-Six",
              "price": 18,
              "whole_bean": true,
              "quantity": 2
             }
          ]
       }
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
      "message": "Successfully checked out"
      }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "quantity": "Quantity must be greater than 0",
      }
    }
    ```

* Error response: Couldn't find a coffee with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found",
      "statusCode": 404
    }
    ```

## User Preferences
### Get all User Preferences
Returns all of User's Preferences

- Require Authentication: False
- Request
  - Method: GET
  - URL: /api/coffee
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Coffee": [
        {
          "id": 1,
          "curator_id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
           ]
         }
       ],
       "Brands": [
         {
            "id": 1,
            "brand": "Verve",
            "city": "Santa Cruz",
            "state": "CA"
         }
       ]
    }
    ```

## Add Query Filters to Get All coffeees

Return coffees filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/coffee
  * Query Parameters
    * page: integer, minimum: 1, maximum: 10, default: 1
    * size: integer, minimum: 1, maximum: 20, default: 20
    * note: string, optional
    * brand: string, optional
    * wash: string, optional
    * process: string, optional
    * origin: string, optional
    * min_price_range: integer, optional, minimum: 0
    * max_price_range: integer, optional, minimum: 0
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Coffee": [
        {
          "id": 1,
          "curator_id": 1,
          "name": "House French Roast",
          "origin": "Guatemala",
          "process": "washed",
          "roast": "medium",
          "coffee_brand": {
              "id": 1,
              "brand": "Verve",
              "brand_story": "Based in Santa Cruz, CA... Surfs up!",
              "city": "Santa Cruz",
              "state": "CA",
              "brand_img": "img.url",
             }
          "price": 15,
          "whole_bean": true,
          "inventory": 200,
          "description": "An accessible espresso-citrus balance that feels essentially democratic",
          "image_url": "image.url"
          "roasting_schedule": [
            {
              "id": 1,
              "day": "Monday"
            },
            {
              "id": 2,
              "day": "Tuesday"
            }
          ],
          "tasting_notes": [
            {
              "id": 1,
              "notes": "stone fruit",
            },
            {
              "id": 2,
              "notes": "berry fruit",
            }
           ]
         }
       ],
       "page": 2,
       "size": 15
    }
    ```

* Error Response: Query parameter validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "page": "Page must be greater than or equal to 0",
        "size": "Size must be greater than or equal to 0",
        "note": "Note is invalid",
        "brand": "Brand is invalid",
        "wash": "Wash is invalid",
        "origin": "Origin is invalid",
        "min_price": "Maximum price must be greater than or equal to 0",
        "max_price": "Minimum price must be greater than or equal to 0"
      }
    }
    ```
