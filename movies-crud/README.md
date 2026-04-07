# ROUTES
   - GET -> GetAllmovies -> getmovies -> /movies
   - GET -> GetMovieByID -> getmovie -> /movies/id
   - POST -> create -> createmovie -> /movies/
   - PUT -> updateMovieData -> updatemovie -> /movies/id
   - DELETE -> deleteMovieData -> deletemovie -> /movies/id


# Packages 
 - fmt : For formatting the implementation of input and output
 - log : logging the unstructured output
 - net/http: handling incoming requests and sends a request to the server
 - math/rand: for providing unique value such as _ID
 - encoding/json : to read the data in json format
 - strconv : it converts the data into string format
 - github/gorilla/mux : imported mux into code
