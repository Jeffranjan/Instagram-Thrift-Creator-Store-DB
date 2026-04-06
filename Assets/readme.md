# Instagram Thrift Creator Store Database Design : Peer Review Project for ChaiCode Web Dev Cohort 2026

## Database Schema

![Database Design Diagram](Instagram-Thrift-Creator-Store-DB.png)

## Explanation

The database design for the Instagram Thrift Creator Store is illustrated in the diagram above. It is designed to support an e-commerce platform where creators can list and sell thrift (second-hand) items through Instagram.

### Key Entities and Relationships

1. **Users/Creators**: Stores information about the creators who sell items and potentially buyers. This table typically includes fields like user ID, username, email, profile information, and authentication details.

2. **Products/Items**: Details about the thrift items available for sale. Fields might include product ID, name, description, price, images, condition, size, and the creator who listed it.

3. **Categories**: To organize products into categories such as clothing, accessories, home goods, etc. This helps in browsing and searching.

4. **Orders/Transactions**: Records of sales and purchases. Includes order ID, buyer ID, product ID, quantity, total price, order date, and status.

5. **Inventory**: To track stock levels of products, ensuring that items are not oversold.

6. **Reviews/Ratings**: Allows buyers to leave feedback on products, helping other users make informed decisions.

### Relationships

- A creator (User) can list many products.
- Products belong to one or more categories (many-to-many relationship possibly).
- Orders link buyers (Users) to products, with quantities and totals.
- Reviews are associated with products and users.

This database design ensures data integrity through proper normalization, efficient querying for the Instagram-integrated thrift store, and scalability as the platform grows.
