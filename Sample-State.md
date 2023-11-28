{
  "entities": {
    "products": {
      "1": {
        "id": 1,
        "name": "microwave",
        "description": "lightning-fast and even cooking...",
        "imageUrl": "product/microwave.png",
        "price": 100.69,
        "rating": 4,
        "category": "appliance"
      },
      "2": {
        "id": 2,
        "name": "hammer",
        "description": "lightweight, durable steel head...",
        "imageUrl": "product/hammer.png",
        "price": 30.23,
        "rating": 3.5,
        "category": "tools"
      },
      "3": {
        "id": 3,
        "name": "Stuffed animal",
        "description": "Soft cute and cuddly friend for...",
        "imageUrl": "product/animal.png",
        "price": 15.61,
        "rating": 5,
        "category": "toys"
      }
    },
    "favoriteItems": {
      "1": {
        "id": 1,
        "user_id": 1,
        "product_id": 2
      }
    },
    "purchaseHistory": {
      "1": {
        "id": 1,
        "userId": 2,
        "product_id": 3,
        "purchase_date": "11/23/2023"
      }
    }
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "favoriteList": ["Cannot add item to list more than once"]
  },
  "session": {
    "currentUserId": 25
  }
}

