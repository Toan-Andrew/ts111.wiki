## API Documentation

### **Authentication**

#### Register
- **URL:** `POST /post-registration`
- **Description:** Create a new user account.
- **Parameters:** `name`, `email`, `password`
- **Response:** User details with authentication token.

#### Login
- **URL:** `POST /post-login`
- **Description:** Authenticate a user and return a token.
- **Parameters:** `email`, `password`
- **Response:** User details with authentication token.

#### Logout
- **URL:** `GET /logout`
- **Description:** Revoke the user's token.
- **Middleware:** `auth`
- **Response:** Success message.

### **User Management**

#### User Profile
- **URL:** `GET /profile`
- **Description:** Display user profile.
- **Middleware:** `auth`
- **Response:** User profile details.

#### Update Profile
- **URL:** `PUT /profile`
- **Description:** Update user profile.
- **Middleware:** `auth`
- **Response:** Updated user details.

### **Product Management**

#### Home Page
- **URL:** `GET /products/admin`
- **Middleware:** `auth`
- **Response:** List of products for admin.

#### Product Details
- **URL:** `GET /products/showdetail2/{id}`
- **Middleware:** `auth`
- **Response:** Display selected product details.

#### Purchase Product
- **URL:** `POST /products/{id}/buy`
- **Parameters:** `address`, `phone`
- **Middleware:** `auth`
- **Response:** Order details and confirmation.

### **Order Management**

#### View Orders
- **URL:** `GET /orders`
- **Middleware:** `auth`
- **Response:** Display list of orders.

#### Delete Order
- **URL:** `DELETE /orders/{id}`
- **Middleware:** `auth`
- **Response:** Success message.

#### Search Orders
- **URL:** `GET /orders/search`
- **Middleware:** `auth`
- **Response:** Display searched orders.

### **Category Management (Admin Only)**

#### View Categories
- **URL:** `GET /categories`
- **Middleware:** `auth`
- **Response:** Display available categories.

#### Create Category
- **URL:** `POST /categories`
- **Parameters:** `name`, `image`
- **Middleware:** `auth`
- **Response:** Created category details.

#### Update Category
- **URL:** `PUT /categories/{id}`
- **Parameters:** `name`, `image`
- **Middleware:** `auth`
- **Response:** Updated category details.

#### Show Products in Category
- **URL:** `GET /categories/{categoryId}/showProducts`
- **Middleware:** `auth`
- **Response:** Display product information in the selected category.

#### Create Product in Category
- **URL:** `GET /categories/{categoryId}/create/product`
- **Middleware:** `auth`
- **Response:** Product creation form.

#### Store Product in Category
- **URL:** `POST /categories/{categoryId}/products`
- **Middleware:** `auth`
- **Response:** Product details after creation.

### **Suggestions Management**

#### Submit Suggestion
- **URL:** `POST /suggestions`
- **Description:** Submit user feedback.
- **Response:** Success message.

#### Search Suggestions (Admin Only)
- **URL:** `GET /suggestions/search`
- **Middleware:** `auth`
- **Response:** Display searched suggestions.

---

This API documentation provides endpoints for user authentication, product management, order handling, category management, and suggestions in the **BrainyReads** platform.

