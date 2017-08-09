# Resource management architecture for CitizenLab

## Previous Status
The app was constituted of a rails, restful, JSON-API backend plus React/Redux in the front end.

### Back End
* PostgreSQL
* Rails
* JSON-API
### Front End
* React
* React-Router
* Redux
* Redux-Saga
* Redux-normalizr / json-api-normalizer
* Reselect

The whole app was divided in two main types of components: 

* _Containers_: React Components with business logic
* _Components_: Components with only view logic

## When I started to work with the app
1. There were only very few Components being used
2. Each Container matched to a specific route in the app
3. Each Container was a single React component containing all the page logic
4. Each Page had is how reducer for the redux store: for example there was a paginated resource called idea. The idea resource was also used by 4 more pages and probably it would have been used by more pages in the future and they were planning to repeat the logic for the idea resource for each page it might be needed in the future.
Just like for resource the same happened for each saga in use, all the constants, API calls, tests & selectors.
5. Finally each component was displaying not only the loading state but also all possible failure states. As a result loading logic was also repeated everywhere without consistency

As a consequence each container had a messy file-structure with a very large amount of repetition.

## My initial proposal - Reusable components

At first I simply proposed them to just as in the philosophy of react I advised them to use reusable components and to stop writing monolithic components.
1. I build a high level component that would deal with loading data and display loading message and error messages consistently.
2. I also build a component from which to extend form components to standardize data sending and error messages according to their own specifications
3. I introduced standards on naming conventions
4. I build reusable components for several resources
5. Extracted the resource’s logic so that it could be shared by the whole app.

At this point we the components where significantly cleaner and easier to read. However there was still space for improvements

## My final proposal - Standard Resources

Infact once I had extracted all the Redux logic to be independent from each page I realized that, because they were using a JSON-API & because their api was restful and all resources were going through the same life-cycle which means the same saga was used for nearly all cases.
My final proposal was to extract all resource loading logic to a single reducer and the asynchronous behavior was controlled by 2 sagas. Moreover these type of abstraction allowed me to create all action creators at runtime according to the conventions we had already agreed upon. The last point was a significant improvement from the previous design. I made very safe to handle actions. Actions did not have to be passed down through the connect method removing the awkwardness of checking the action’s proptype.
Furthermore creating actions in such was not only reduced the amount of code 10 fold but it also made dispatching actions and catching misspellings very very simple.

At this point the resources available could be set as a configuration and nested; this would immediately be reflected as different API calls and properly saved in the store. This is how the configuration looked like. Functionalities would define what we would like to do with the resource, statuses where the stages of the request and resource where of course the name of the resource.

```jsx
export const functionalities = ['load', 'create', 'delete', 'reset', 'update'];
export const statuses = ['request', 'requested', 'success', 'error', 'failed'];
export const resources = ['user', 'area', ['project', 'phase'], 'page', 'topic', 'event', ['idea', 'vote'], 'vote'];
```

Usage of actions was now expressive and concise. We only needed to import the action object as

```jsx
import { actions } from 'resources';
```
and the specific action could be retrieved as
```jsx
actions.page.update.request
```

Module scoping for different actions was no longer necessary as the function, and status of an actions was semantically scoped within the ```actions``` object. Moreover; following the [standard flux action](https://github.com/acdlite/flux-standard-action) standard each action would carry a metatag with additional information which made it possible to rely much less type constant which was auto generated yet accessible as:
```jsx
actions.page.update.request.type
```

Finally having created all the actions at once allowed us to bound them to the store dynamically so that we could dispatch as:
```jsx
actions.page.update.request.dispatch
```
without using the connect method.


