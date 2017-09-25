Each document displayed in ww1 "collection" has a data field containing its metadata (title in different languages, date of the item etc..)

Here are a few rules to take into account when compiling them in google spreadsheet.

Available `document.type` types are related to how to interpret the *media file* (cfr. the behaviour of [the component in the source code](https://github.com/C2DH/ww1/blob/master/src/components/CollectionItemPreview/CollectionItemPreview.js)):
* `pdf`
* `image`
* `video`
* `audio`

Available `document.data__type` types are related to a more abstract type of resource - though, there are some redundancies:

* `correspondence`
* `audio`
* `video`
* `physical object`
* `other`
* `newspaper clipping`

