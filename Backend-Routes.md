## **Api Endpoints**

&nbsp;

### **Users**
  * `GET /api/users/:id` ~ returns the users information in a dashboard format with a list of stocks in a portfolio
  * `POST /api/users` ~ sign up


&nbsp;

### **Session**
  * `POST /api/session` ~ login
  * `DELETE /api/session` ~ logout 

&nbsp;

### **Asset/Stock Detail**
  * `GET /api/securities` ~ returns relevent securites (filtered by data/params)
  * `GET /api/securities/:id` ~ returns owned securities
  * `POST /api/securities` ~  picks security to put in portfolio
  * `DELETE /api/securities/:id` ~ deletes security that is in portfolio

&nbsp;

### **Trade**
  * `POST /api/trades/:buy` ~ buys security to go long in the market
  * `POST /api/trades/:sell` ~ sells security to go short in the market
  * `DELETE /api/trades/:id` ~ closes trade 
  
*Note: uses wildcard that is only identified in two distinct ways <kbd>buy</kbd> and <kbd>sell</kbd>

&nbsp; 

### **WatchList**
  * `GET /api/watchlist` ~ returns all stocks being watched
  * `DELETE /api/watchlist/:id` ~ removes stock from watchlist


&nbsp;

### **Asset/Stock Search**
  * `GET /api/assets` ~ returns relevent securites (filtered by data/parmams)
  * `POST /api/assets` ~  picks security to put in watchlist
  * `DELETE /api/assets/:id` ~ deletes security that is in watchlist


