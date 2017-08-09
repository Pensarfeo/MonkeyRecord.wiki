### Resource management architecture for CitizenLab

## Previous Status
The app was constituted of a rails, restful, JSON-API backend plus React/Redux in the front end.

# Back End
* PostgreSQL
* Rails
#JSON-API
* Front End
* React
* React-Router
* Redux
* Redux-Saga
* Redux-normalizr / json-api-normalizer
* Reselect

## Previous Status - React
The whole app was divided in two main types of components: 

* Containers: React Components with business logic
* Components: Components with only view logic

# When I started to work with the app
1. There were only very few Components being used
2. Each Container matched to a specific route in the app
3. Each Container was a single React component containing all the page logic
4. Each Page had is how reducer for the redux store: for example there was a paginated resource called idea. The idea resource was also used by 4 more pages and probably it would have been used by more pages in the future and they were planning to repeat the logic for the idea resource for each page it might be needed in the future.
Just like for resource the same happened for each saga in use, all the constants, API calls, tests & selectors.
5. Finally each component was displaying not only the loading state but also all possible failure states. As a result loading logic was also repeated everywhere without consistency

## My initial proposal - Reusable components

At first I simply proposed them to just as in the philosophy of react I advised them to use reusable components and to stop writing monolithic components.
1. I build a high level component that would deal with loading data and display loading message and error messages consistently.
2. I also build a component from which to extend form components to standardize data sending and error messages according to their own specifications
3. I introduced standards on naming conventions
4. I build reusable components for several resources
5. Extracted the resource’s logic so that it could be shared by the whole app.

My initial proposal - Reusable components
When I started to work with the app
1. Just as in the philosophy of react I advised them to use reusable components and to stop writing monolithic components.
2. I build a high level component that would deal with loading data and display loading message and error messages consistently.
3. I also build a component from which to extend form components to standardize data sending and error messages according to their own specifications
4. I introduced standards on naming conventions
5. I build reusable components for several resources
6. Extracted the resource’s logic so that it could be shared by the whole app.

## My final proposal - Standard Resources

Once I extracted all the Redux logic to be independent from each page I realized that, because they were using a JSON-API & because their api was restful and all resources were going through the same life-cycle which means the same saga was used for nearly all cases.
My proposal was to extract all resource loading logic to a single reducer and the asynchronous behavior was controlled by 2 sagas. Moreover these type of abstraction allowed me to create all action creators at runtime according to the conventions we had already agreed upon. The last point was a significant improvement from the previous design. I made very safe to handle actions. Actions did not have to be passed down through the connect method removing the awkwardness of checking the action’s proptype.
Furthermore creating actions in such was not only reduced the amount of code 10 fold but it also made dispatching actions and catching misspellings very very simple. 


