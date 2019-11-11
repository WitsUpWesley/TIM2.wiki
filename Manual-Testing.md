The Manual Testing that we have done:

Logging in:
With invalid credentials
Popups show that invalid credentials
Valid credentials
Logs in to home page.

Signing up:
Can it sign up with an existing username, no.
If passwords do not match it doesn't allow sign up.

Once Signed In:
If your shop has been created you cannot create a new one we did this by disabling and hiding the create shop button.
If you have not created a shop, the create shop button is enabled.

If logout is clicked the user is logged out and cannot go back to home page without logging back in.


Searching for products returns only one of the repeated products from the table(fields are duplicated with different linked Items, so only one must be returned)
If there are no matches then no results are displayed.
You can click on one of the products returned from the search, it takes you to the Order Page.

Once the view shops button is clicked all the shops are displayed and are clickable. 
Checked this against the database and all shops were shown.

Once a shop is clicked all its products were shown.
Once again tested with the table of shops and products.

If a product is clicked an order can be placed.

An order is not placed if quantity is 0.

Once an order is placed you can view it in "My Orders" correctly. 
All the orders placed were reflected in this page. 
Only orders made by the logged in user were displayed.

We tested with a user that had a shop.
Items could be created with unique names.
Item quantities could be updated as well accordingly.
New products could be created using the added items and specific quantities.
Products could also be deleted.

If an order was placed to a shop the shop owner could view it and change the status too.
Processing, Accepted, Shipped and Completed or Cancelled.