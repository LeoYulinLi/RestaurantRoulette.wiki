### Architecture

The app is centered around two core backend features (that will be implemented using the MERN stack): 
* internal DB to store visited locations and user profiles that will heavily influence selection outcomes shown on frontend.
* Yelp API extensibility that will make use of user selection forms and map data to automate some of the search profiling.

On the frontend, React will allow for a single-page UI to make this application easy to use on desktop, and allow for a seamless mobile experience as well.

### Considerations

*allowing location demographics to be a potential criteria point (i.e. allowing a user to stretch and collapse a radius of miles in which potential Yelp API endpoints can be drawn from) can potentially significantly increase the complexity of our frontend design, as designing an interactive map to flow with the rest of our user form data can take shape in many ways.

*Correctly saving group profiles while also allowing for users to add additional users overtime without disturbing the bank of past results will need to be carefully designed