# List of things that still need attention :

## Indexes
- [ ] Periodic rebuilding
- [ ] Reloading after a rebuild
Probably need to keep a thread running to do this
Maybe wise to create a class handling all these tasks (and thread-protect it as well??)

## Find a similar image just from the image
This is a difficult task because the image query is not in the index.
- [ ] Need a proper pipeline of the Feature Computation -> Transformation to Index Element -> Search
This is easier or not depending on the type of feature and indexing

## Others
- [ ] (Easy) implements the equivalent of the `image_url` functions with `id` (GET, PUT, DELETE) of element and search
- [ ] (Easy) change the endpoints to all have `api/v1` at the beginning for cleanliness
- [ ] GET on an image should give back information about the features computed and wether and the indexes it is part of

