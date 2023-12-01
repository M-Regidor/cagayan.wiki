```json
{
  "entities": {
    "products": {
      "1": {
        "id": 1,
        "name": "microwave",
        "description": "lightning-fast and even cooking...",
        "price": 100.69,
        "rating": 4,
        "category": "appliance"
      },
      "2": {
        "id": 2,
        "name": "hammer",
        "description": "lightweight, durable steel head...",
        "price": 30.23,
        "rating": 3.5,
        "category": "tools"
      },
      "3": {
        "id": 3,
        "name": "Stuffed animal",
        "description": "Soft cute and cuddly friend for...",
        "price": 15.61,
        "rating": 5,
        "category": "toys"
      }
    },
    "cartItems": {
      "1": {
        "id": 1,
        "userId": 2,
        "productId": 4,
        "quantity": 4
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "userId": 1,
        "productId": 2,
        "body": "Awesome use it every day!"
      }
    }
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "Review": ["Review body can't be less than 5 characters"]
  },
  "session": {
    "currentUserId": 25
  }
}
