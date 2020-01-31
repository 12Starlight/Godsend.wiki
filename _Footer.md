
Our Components are organized as follows:
  * root
    * <kbd>App</kbd>
      * <kbd>NavBar</kbd>
      * (main component goes here)
      * <kbd>Footer</kbd>

&nbsp;

The following routes, defined in <kbd>App</kbd>, will render components between `NavBar` and `Footer`.

  * / 
    * <kbd>splash</kbd>
  * /login
    * <kbd>SessionForm</kbd>
  * /signup
    * <kbd>SessionForm</kbd>
  * /watchlist
    * <kbd>WatchListIndex</kbd>
      * `WatchListIndexItem` 
  * /users/:userId 
    * <kbd>ProfileComponenet</kbd>
      * `AssetPortfolio`
      * `Dashboard`
    * <kbd>WatchListIndex</kbd>
      * `WatchListIndexItem`
