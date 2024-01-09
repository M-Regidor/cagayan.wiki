# Frontend Routes
```JavaScript
  {
    path: "/",
    element: <Home/>,
  },
  {
    path: "products",
    element: <ProductHome/>,
    children: [
        {
          index: true,
          element: <ProductIndex/>
        },
        {
          path: ":productId",
          element: <ProductShow/>
        },
        {
          path: ":productId/create-review",
          element: <ReviewForm/>
        },
        {
          path: ":productId/edit-review/:reviewId",
          element: <ReviewForm/>
        }
    ]
  },
  {
      path: "category/:category",
      element: <SearchProducts/>
  },
  {
    path: "search/:keyword",
    element: <SearchProducts/>
  },
  {
    path: "cart",
    element: <CartItemIndex/>
  },
  {
    path: "login",
    element: <NewSessionForm/>
  },
  {
    path: "signup",
    element: <NewUserForm/>
  },
  {
    path: "*",
    element: <Navigate to={"/"}/>
  }
```