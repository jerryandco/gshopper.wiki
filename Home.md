Components:
1.Navbar
  a. Home
    -extras after finish basic functionality
  b. All products/filtered products
    -individual product w/in possible
  c. Individual product
    -Accessible from all products and individual categories.
  d. Current user/nothing if no user logged in
    -This is user profile page
  e. Sign up/nothing if user signed in
    -This is sign up form
  f. Log in/nothing if user signed in
    -This is sign in form/or dropdown/or automatic form(exists on its own)
  g. Cart
  h. Complete order
    -Located only within cart component
  i. Admin component/nothing if not admin
    These components are all w/in admin
    1. Link to add new product(or dropdown)
    2. Link to add new category(or dropdown)
    3. Link to individual product edit
    4. Link to indvidual users edit
    5. Link to individual category edit
    6. Link to individual order edit
Redux and database in relation to the components:
1. Home
  -Initial fetch of all data
2. All Products
  -Add quantity and product to cart -- Redux
  -No database touching
3. Individual Products
  -Add quantity and product to cart -- Redux
  -No database touching
4. User Profile Page
  -Thunk to put order cancelled
  -Thunk to put name/email/etc of user
  -Thunk to create a review for a product
5. Sign Up
  -Thunk to create new user
6. Cart
  -Thunk to put data on cart redux, no DB
7. Place Order
  -Thunk to create new order
8. Admin
  a:Add new Product = thunk create product
  b:Add new Category = thunk create category
  c:Edit a Product = thunk put the product
  d:Edit a User = put
  f:Edit a Category = put
  g:Edit an Order = put
Particularities for Components(things that need to happen)
1. Home - figure that out in the future
2. All Products
  a. Filter Options based on categories
  b. Search for individual products
  c. Add product/quantity to cart
  d. Each product view has a link to the product
  e. If product has no stock, it is not seen
3. Single Product
  a. Adding to cart/quantity
  b. Visual as in names, image, etc.
4. User Profile Page
  a. Info/visual
  b. All previous orders displayed
  c. Current order(if there is one) and option to cancel the order
  d. Review buttons next to order items to review them
    i. Should be a star rating and a text rating
5. Sign Up
  a. Form with all  needed data
6. Log In
  a. Google Sign In
  b. Facebook Sign In
7. Log Out
  a. Only seen when user logged in or just signed up
  b. Session state???
8. Cart
  a. Is everything seen that was added to cart?
  b. Remove item/change quantity options/buttons
  c. Does page persist when reloaded? Workshop says:
      you may use sessionStorage, localStorage, cookies or JWT for this
  d. Button to place order
9. Complete Order
  a. Form with necessary data to fill in
  b. Confirmation button
  c. Automatic email after confirmed
  d. Redirect to something?
10. Admin
  a. Add product or category
  b. All products listed somewhere as a link? Leading to form to edit product.
  c. All orders listed, should be able to edit status (Created, Processing, Cancelled, or Completed)