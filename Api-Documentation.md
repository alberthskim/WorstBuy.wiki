# Items

All users whether they are logged in or not may view all items.
```GET /api/items```


# Reviews

Get All User's Review
```GET /api/users/:id/reviews```

Get all reviews on an item.
```GET /api/items/:id/reviews```

Post A Review.
```POST /api/items/:id/reviews``` 

Update A Review.
```PUT /api/items/reviews/:id``` 

Delete a Review.
```DELETE /api/items/reviews/:id```

# Cart
Get User's Cart
```GET /api/users/:id/carts```

Add to User's Cart
```POST /api/users/:id/carts```

Update User's Cart
```PUT /api/users/carts```

Delete User's Cart
```DELETE /api/users/:id/carts```
