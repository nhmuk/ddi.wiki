In general, one file = one content item, e.g. one team, or one project. Each file will have a content _type_ associated with it. There are several of these content types available (with scope to add more if necessary):
- teams
- projects
- posts
- people
- nav

A content type defines metadata and allows the items to be grouped together in logical ways. These groups can also reference each other.

Some special pages do not have a content type because they do not need to be grouped or used in the ways other content does. These are pages like _/about_, _/contact_, etc.

## Teams

Each `teams` file represents a single team within DDI, e.g. [the Digitisation team](https://nhmuk.github.io/ddi/teams/digitisation).

These go in the `src/teams/` folder. The [template](https://github.com/nhmuk/ddi/blob/main/_content_templates/team.md) has an explanation of the metadata for this content type.

## Projects

Each `projects` file represents a single project within DDI, e.g. [the Data Portal](https://nhmuk.github.io/ddi/projects/data-portal). These can be huge, long-term projects with multiple publication outputs, or they can be tiny single-person pet projects.

These go in the `src/projects/` folder. The [template](https://github.com/nhmuk/ddi/blob/main/_content_templates/project.md) has an explanation of the metadata for this content type.

## Posts

Each `posts` file represents a single blog post.

These go in the `src/posts/` folder. The [template](https://github.com/nhmuk/ddi/blob/main/_content_templates/post.md) has an explanation of the metadata for this content type.

## People

Each `people` file represents a single person, e.g. [Vince](https://nhmuk.github.io/ddi/people/vince-smith).

These go in the `src/people/` folder. The [template](https://github.com/nhmuk/ddi/blob/main/_content_templates/person.md) has an explanation of the metadata for this content type.

## Nav

`nav` pages group other types of content, e.g. [the teams overview page](https://nhmuk.github.io/ddi/teams). These don't need to be changed on a regular basis.

These go in the `src/nav/` folder. There's no template for these.