#### What is going away
The repeat template from the Stacks 2 API along with its companion templates:
```
%[repeat n]%
%id=repeatIndex%
%[endrepeat]%
```

#### Why is it going away
As noted in the [API documentation](http://info.yourhead.com/template-variables/#RepeatingBlocks) for the past year, the performance of repeat is very poor. It's the cause of many stacks support requests. It is also very inflexible, not allowing customers to reorder items. The bottom line is that it makes customers unhappy, so we built something better.


#### When is it going away
The exact date is not known, but it will be at least 12 months from the release of Stacks 3. The hope is that in that time most developers and customers will already have moved to new stacks with the improved api and improved features.


#### When will it be replaced
Even though repeat will be with us for another year, the replacement is already here. If you're adding new features or building new stacks, you'll want to use the new API.

#### What will replace it
Repeats were primarily used for sub-elements of content or containers with identical content. We've added a way for the user to add specific sub-stacks. These stacks can be completely wrapperless, confined only to your stack(s) and hidden in the library.
Furthermore, they're performant and since they're just stacks, the user can drag/drop/delete them in the usual way.

The Image Fun stack is a complete working example stack that uses the addTypes API. It's [open source and here on GitHub](https://github.com/yourhead/ImageFunStack).

