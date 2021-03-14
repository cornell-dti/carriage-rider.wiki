## RidesProvider

RidesProvider is a Provider class that manages rides retrieved from the backend that holds variables, functions, and objects that can be accessed from everywhere through the app without needing to either fetch repeatedly or pass parameters around.

### fetchAllRides
 Fetches past rides, upcoming rides, and current ride from the backend. Uses AppConfig `[config]` and AuthProvider `[authProvider]` to pass in as arguments for each ride helper function: `fetchCurrentRide`, `fetchPastRides`, and `fetchUpcomingRides`. Notifies client if the object containing rides may have changed

### fetchCurrentRide

### fetchPastRides

### fetchUpcomingRides

### createRide
