This is a pixel-perfect clone of Robinhood, an app to easily buy and sell stocks.

### 1. Auth (~1 day)
  - New account creation
  - login
  - guest/demo login

### 2. Deploy to heroku (~0.5 day)
  
### 3. Production README (~0.5 day)
  - [Example production README](https://open.appacademy.io/learn/swe-in-person/full-stack-project/production-readme)

### 4. Dashboard + Portfolio (~2 day)
  - When a user is logged in, their dashboard displays account details.
  - An overview of a users' portfolio value and stocks is displayed
  - A summary of the metrics for each stock owned by the user are displayed

### 5. Asset/Stock Detail (~2 day)
  - Clicking on a stock displays a show page
  - The show page has a time series for the stock value
  - Metrics related to the users investment in the stock are shown

### 6. Watchlist (~1 day)
  - A user can create a watchlist for a set of stocks
  - There is an index page associated with a list
  - The watchlist index page displays each stock being watched with links
    to their show pages
  - Watchlists will implement CRUD features, allowing users to create, read, update, and delete.

### 7. Asset/Stock Search (~1 day)
  - There is a search bar in the nav to search for stocks/assets
  - When text is entered into the search bar, results are shown in a popup (debounced?)
  - The results are links to the show pages for the assets/stocks