**If you're just creating content pages, you probably don't need to worry about any of this.**

This project uses eleventy's [collections/tags](https://www.11ty.dev/docs/collections) to make a sort of pseudo-database. Custom [filters](https://www.11ty.dev/docs/filters) are used to retrieve and manipulate data.

Each tag corresponds to a collection of related pages. Not every collection is tied to a tag (e.g. the `all` collection contains every page regardless of tags), but every tag has a corresponding collection. A set of "meta-tags" has been added to group content together in a consistent way; e.g. `teams` items are all tagged with `content:teams`, and so on.

The pages then use filters (essentially, JavaScript functions inserted into templates) to retrieve requested data.

You can retrieve data in two ways:
1. by having the ID, e.g. finding the author of a blog
2. by finding all the items related to one for which you have the ID, e.g. finding all the blogs that mention a specific project.

In a relational database we'd have linking tables to do lookups, but here we have to just put the data in the place that seems most intuitive. In some places, the relationship can be defined on either side, which isn't ideal - in those cases, the data defined on the item itself are the "featured" items, and the data defined elsewhere are the "all" or "other" items. An example of this can be seen on the [people.njk](https://github.com/nhmuk/ddi/blob/main/src/_includes/content/person.njk) template, in the "projects" and "posts" sections.