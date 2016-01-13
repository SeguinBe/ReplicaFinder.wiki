# List of things that still need attention :

## DB
- [ ] Finally clean the wikiart db (from the base, add 'origin' and remove duplicate)
- [ ] Set proper index for image_url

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
- [ ] Implements the equivalent of the `image_url` functions with `id` (GET, PUT, DELETE) of element and search _(Easy)_
- [ ] Change the endpoints to all have `api/v1` at the beginning for cleanliness _(Easy)_
- [ ] GET on an image should give back information about the features computed and wether and the indexes it is part of

## Text-Search _(low priority)_
- [ ] Create text indexes for the database for fields `metadata.author` and `metadata.title`
- [ ] Add of a textual search API
