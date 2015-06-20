
### Changes that your stack can make today to get ready for S3

#### API changes that break current stacks

- *there are no known breaking changes at this time*
All stacks that have adhered to the API and follow best practices in web design should work in Stacks 3 without modification.

#### API changes that may cause issues with some stacks
The default version of jQuery is now v2. It came out a very long time ago. Any stack following best practices should have updated well over a year ago. Stacks that still need more time (OMG, 2yrs wasn't enough?!? LOL) can request v1 from the API. See the link below for more info.

- [jQuery](https://github.com/yourhead/s3/wiki/jQuery)

#### API that changes that you should implement to have a nice looking Stacks 3 experience
The library now has retina icons and supports more icon sizes.  Stacks will scale icons (even Stacks 1 -- sized icons) but your users will have a nicer experience if you provide the new sizes as well. There is also author info and tags. These are both compatible with the existing RapidWeaver author info and the current group tag.

- [Icons](https://github.com/yourhead/s3/wiki/Icons)
- [Author](https://github.com/yourhead/s3/wiki/Author)
- [Tags](https://github.com/yourhead/s3/wiki/Tags-and-Groups)


#### API improvements for building better stacks
These are a few of the many API improvements that have been added to stacks.  For more details please see the other example stacks on github or follow along in the Slack channel.

- [Page Scoped HTML](https://github.com/yourhead/s3/wiki/pageScopedHTML)
- [View Mode](https://github.com/yourhead/s3/wiki/View-Mode)
- [Library Search](https://github.com/yourhead/s3/wiki/Library-Search)

#### API that has been marked for removal and will be removed after a 12-month transition period
Repeat will be going away, but you have at least a whole year to think about how to migrate to the new API -- which is a lot faster and more feature rich.

- [Repeat](https://github.com/yourhead/s3/wiki/Repeat)