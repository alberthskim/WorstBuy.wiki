# Items

All users whether they are logged in or not may view all items.
```GET /api/items```


# Reviews

Get All Reviews
```GET /api/reviews```

Get all reviews on an item.
```GET /api/products/:id/reviews```

Post A Review.
```POST /api/products/:productId/reviews``` 

Update A Review.
```PUT /api/products/:productId/reviews/:reviewId``` 

Delete a Review.
```DELETE /api/products/:productId/reviews/:reviewId```

# Cart
Get User's Cart
```GET /api/users/:id/carts```

Add to User's Cart
```POST /api/users/:id/carts```

Update User's Cart
```PUT /api/users/carts```

Delete User's Cart
```DELETE /api/users/:id/carts```
