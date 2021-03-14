## RidesProvider

RidesProvider is a Provider class that manages rides retrieved from the backend that holds variables, functions, and objects that can be accessed from everywhere through the app without needing to either fetch repeatedly or pass parameters around.

### fetchAllRides
Fetches past rides, upcoming rides, and current ride from the backend. Uses AppConfig `[config]` and AuthProvider `[authProvider]` to pass in as arguments for each ride helper function: `fetchCurrentRide`, `fetchPastRides`, and `fetchUpcomingRides`. It notifies the client if the object containing rides may have changed.

### fetchCurrentRide
Fetches the most current ride from the backend by using the baseUrl of `[config]` and the rider id from `[authProvider]` using a HTTP GET request.
The current ride that is retrieved from the backend is the soonest ride within the next 30 minutes for the rider with the associated id (if it exists).

### fetchPastRides
Fetches a list of rides that have already occurred from the backend by using the baseUrl of `[config]` and rider id from `[authProvider]` using a HTTP GET request. Past rides are sorted and displayed in order of their initial start time.

### fetchUpcomingRides
Fetches a list of upcoming rides from the backend by using the baseUrl of `[config]` and rider id from `[authProvider]` using a HTTP GET request. Upcoming rides are sorted and displayed in order of their start time.

### createRide
Creates a ride in the backend by using a HTTP POST request with the following fields: the location id if `[startLocation]` or `[endLocation]` is an already existing location or just the location name if it is a new location (not in backend yet) and a DateTime string converted into UTC time zone for `[startTime]` and `[endTime]`.
