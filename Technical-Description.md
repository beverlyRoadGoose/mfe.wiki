The application is a small app that interfaces with [The Movie Database](https://www.themoviedb.org/) API, to present to a user the current popular movies & the top movies of all time. A user can also view a few details about each movie on a dedicated page.

The app is split into 2 parts:
- The front end, which is this repository, written in Javascript & Handlebars, using the [EmberJS](https://www.emberjs.com/) framework.
- The Backend, which can be found in [this repository](https://github.com/beverlyRoadGoose/mbe), written in Java, using the [Spring](https://spring.io/) framework. A kotlin version of the backend can also be found in [this repository](https://github.com/beverlyRoadGoose/mbe-kotlin).

Both parts of the application are hosted separately on [Heroku](https://www.heroku.com/):
- [Front End](https://movies-fe.herokuapp.com/)
- [Back End](https://movies-be.herokuapp.com/)

A short video demonstrating the app can be viewed [here](https://youtu.be/ulKBxOVXmZg)

### Back End
The backend does all the communications with the external API, managing all the parameters and making the calls as  documented by [The Movie Database](https://www.themoviedb.org/).

All the results are made available to the front end via to rest end points:
- `/top` to get the top movies of all time.
- `/popular` to get the popular movies at the time the request was made.

There is a swagger documentation of the backend API available [here](https://movies-be.herokuapp.com/swagger-ui.html#/)

Both endpoints support offsets to enable querying the lists from different points - rather than always querying the full list at once, a client can get the result in bits, and call back for more movies if/when needed. The front end application takes advantage of this to create an endless scroll effect. 

The whole application could have been developed on just the front end, but I chose to split the networking logic into the java backend to take advantage of its strong typing, scoping, object orientation and exception handling especially for the network calls.

The external API provided responses in json which I convert into my own defined entities, to do some minor processing, and then pass on just the data I need to the querying client, also in json.

### Front End
The front end app handles the rendering of the json results to the user in a friendly way. It makes calls to the backend end points (top/popular) depending on the users selection, and renders them on the page.

A good feature of the app is that it automatically makes calls for the next set of results when a user gets towards the end of the currently displayed movies. Each movie can be clicked to navigate to page that plays the movie trailer, shows the release year, and the plot synopsis of the movie.