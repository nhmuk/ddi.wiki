**If you're just creating content pages, you probably don't need to worry about any of this.**

This project uses eleventy's [collections/tags](https://www.11ty.dev/docs/collections) to make a sort of pseudo-database. Custom [filters](https://www.11ty.dev/docs/filters) are used to retrieve and manipulate data.

Each tag corresponds to a collection of related pages. Not every collection is tied to a tag (e.g. the `all` collection contains every page regardless of tags), but every tag has a corresponding collection. A set of "meta-tags" has been added to group content together in a consistent way; e.g. `teams` items are all tagged with `content:teams`, and so on.

The pages then use filters (essentially, JavaScript functions inserted into templates) to retrieve requested data.

You can retrieve data in two ways:
1. by having the ID, e.g. finding the author of a blog
2. by finding all the items related to one for which you have the ID, e.g. finding all the blogs that mention a specific project.

## Defining relationships

In a relational database we'd have linking tables to do lookups, but here we have to just put the data in the place that seems most intuitive. In some places, the relationship can be defined on either side, which isn't ideal - in those cases, the data defined on the item itself are the "featured" items, and the data defined elsewhere are the "all" or "other" items. An example of this can be seen on the [people.njk](https://github.com/nhmuk/ddi/blob/main/src/_includes/content/person.njk) template, in the "projects" and "posts" sections.

To add a relationship to another item, add a list variable to the frontmatter with the content type as a title and the item slug as an entry. e.g. to add a reference to the Science Platforms team (whose metadata is in `teams/science-platforms.md`) from another file, you would add this to the frontmatter:
```
teams:
  - science-platforms
```

## Retrieving data

If you have a single ID and you want to get the metadata for that item in a different file, use the `item` filter. e.g. to get the data from the `people` file for the author `example-person` in a blog post template:
```njk
{% set authorData = 'example-person' | item('content:people') %}
```

You can also do this for lists of people, e.g. for the list of people in a `teams` or `projects` file:
```njk
{% set peopleData = people | item('content:people') %}
```

To retrieve all items within a collection that reference a file, use the `related` filter. e.g. to get all `posts` referencing the Science Platforms team:
```njk
{% set platformPosts = collections['content:posts'] | related('team:science-platforms') %}
```