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
      "zipcode": "94111"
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
      "zipcode": "94111"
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
      "zipcode": "94111"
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
          "name": "Streetlevel",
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

### Update a coffee listing
Updates and returns an existing business.

- Require Authentication: True
- Require Proper Authorization: Business must belong to the current logged in user.
- Request
  - Method: PUT
  - URL: /api/biz/<int:biz_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "The JAMB",
      "address": "86 Task Lane",
      "city": "Harbor City",
      "state": "California",
      "country": "United States of America",
      "zipcode": "98675",
      "price_range": "$$",
      "phone_number": "123-456-7890",
      "types": [
        {
          "id": 1,
          "type": "Bakeries",
          "alias": "bakeries",
        },
        {
          "id": 2,
          "type": "Donuts",
          "alias": "donuts",
        }
      ],
      "transactions": [
        {
          "id": 1,
          "transaction": "pickup",
        },
        {
          "id": 3,
          "transaction": "delivery",
        },
      ],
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
      "owner_id": "1",
      "name": "The JAMB",
      "address": "86 Task Lane",
      "city": "Harbor City",
      "state": "California",
      "country": "United States of America",
      "zipcode": "98675",
      "price_range": "$$",
      "phone_number": "123-456-7890",
      "start_time": "0900",
      "end_time": "2000",
      "types": [
        {
          "id": 1,
          "type": "Bakeries",
          "alias": "bakeries",
        },
        {
          "id": 2,
          "type": "Donuts",
          "alias": "donuts",
        }
      ],
      "transactions": [
        {
          "id": 1,
          "transaction": "pickup",
        },
        {
          "id": 3,
          "transaction": "delivery",
        },
      ],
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
         "name": "Name of business is required.",
         "address": "Address is required.",
         "city": "City is required.",
         "state": "State is required.",
         "country": "Country is required.",
         "zipcode": "Zip code is required.",
         "lat": "Latitude is required.",
         "lng": "Longitude is required.",
         "lat": "Latitude must be between -90 and 90.",
         "lng": "Longitude must be between -180 and 180.",
         "price_range": "Price range is required.",
         "start_time": "Business start time is required.",
         "end_time": "Business end time is required.",
       }
    }
    ```
- Error Response: Couldn't find a Business with the Specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```


### Delete a Business
Deletes an existing business.

- Require Authentication: True
- Require Proper Authorization: Business must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/biz/<int:biz_id>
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
- Error Response: Couldn't find a Business with the Specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```




## Review
### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/reviews/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "user_id": 1,
          "business_id": 1,
          "review": "The best flapjacks I've ever had in my life!",
          "rating": 5,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith"
          },
          "Business": {
            "id": 1,
            "owner_id": 1,
            "address": "86 Task Lane",
            "city": "Harbor City",
            "state": "California",
            "country": "United States of America",
            "lat": 33.8121,
            "lng": 117.9190,
            "name": "The JAMB",
            "price_range": "$$",
            "phone_number": "123-456-7890",
            "start_time": "0900",
            "end_time": "2000",
            "avg_rating": 4.5,
            "preview_image": "image.url",
            "types": [
              {
                "id": 1,
                "type": "Bakeries",
                "alias": "bakeries",
              },
              {
                "id": 2,
                "type": "Donuts",
                "alias": "donuts",
              }
            ],
            "transactions": [
              {
                "id": 1,
                "transaction": "pickup",
              },
              {
                "id": 3,
                "transaction": "delivery",
              },
            ],
          },
          "Review_Images": [
            {
              "id": 1,
              "review_id": 1,
              "business_id": 1,
              "url": "image.url"
            }
          ]
        }
      ]
    }
    ```

### Get all Reviews by a Business's id

Returns all the reviews that belong to a Business specified by id.

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/biz/<int:biz_id>/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "user_id": 1,
          "business_id": 1,
          "review": "This was an awesome business!",
          "rating": 5,
          "created_at": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith"
            "email": "john.smith@gmail.com",
            "profile_pic": "profile_pic.url",
            "zipcode": "99999"
          },
          "Review_Images": [
            {
              "id": 1,
              "review_id": 1,
              "business_id": 1,
              "url": "image.url"
            }
          ],
        }
      ]
    }
    ```

* Error response: Couldn't find a business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "statusCode": 404
    }
    ```
### Create a Review by a Business's id
Create and return a new review for a Business specified by id.

* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/biz/<int:biz_id>/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review_body": "I loved the vibe~",
      "rating": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "business_id": 1,
      "review": "I loved the vibe~",
      "rating": 5,
      "created_at": "2021-11-19 20:39:36"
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
        "review": "Review text is required",
        "rating": "Rating must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
      "status_code": 404
    }
    ```

* Error response: Review from the current user already exists for the Business
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this business",
      "status_code": 403
    }
    ```

### Add an Image to a Review based on the Review's id

Create and return a new image for a review specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/reviews/<int:review_id>/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image.url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "review_id": 1,
      "business_id": 1,
      "url": "image.url"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Review

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/<int:review_id>
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "I loved the vibe~",
      "rating": 5,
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
      "user_id": 1,
      "business_id": 1,
      "review": "I loved the vibe~",
      "rating": 5,
      "created_at": "2021-11-19 20:39:36"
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
        "review": "Review text is required",
        "rating": "Rating must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "status_code": 404
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/<int:review_id>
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

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "status_code": 404
    }
    ```

## Images

### Delete a Business Image

Delete an existing image for a Business.

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/images/<int:image_id>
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

* Error response: Couldn't find a Business Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business Image couldn't be found",
      "status_code": 404
    }
    ```

### Delete a Review Image

Delete an existing image for a Review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/images/<int:image_id>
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

* Error response: Couldn't find a Review Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review Image couldn't be found",
      "status_code": 404
    }
    ```

## Add Query Filters to Get All Businesses

Return businesses filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/biz
  * Query Parameters
    * page: integer, minimum: 1, maximum: 10, default: 1
    * size: integer, minimum: 1, maximum: 20, default: 20
    * type: string, optional
    * min_lat: float, optional
    * max_lat: float, optional
    * min_lng: float, optional
    * max_lng: float, optional
    * min_price_range: integer, optional, minimum: 0
    * max_price_range: integer, optional, minimum: 0
    * city: string, optional
    * state: string, optional
    * zipcode: string, optional
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Businesses":[
        {
          "id": 1,
          "name": "McDonald's",
          "owner_id": 1,
          "address": "123 Disney Lane",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "zipcode": "98765",
          "lat": 37.7645358,
          "lng": -122.4730327,
          "name": "App Academy",
          "price_range": 1,
          "phone_number": "111-111-1111",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36",
          "preview_image": "image.url"
        }
      ],
      "page": 2,
      "size": 25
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
        "max_lat": "Maximum latitude is invalid",
        "min_lat": "Minimum latitude is invalid",
        "min_lng": "Maximum longitude is invalid",
        "max_lng": "Minimum longitude is invalid",
        "min_price": "Maximum price must be greater than or equal to 0",
        "max_price": "Minimum price must be greater than or equal to 0"
      }
    }
    ```
