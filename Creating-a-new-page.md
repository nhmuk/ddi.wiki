**First, read about [content types](../wiki/Content-types).**

1. Copy the template file from `_content_templates` to the relevant `src` folder
2. Rename the new file to something sensible (the filename is how it will be referenced from other files), with a `.md` extension
3. (optional but strongly encouraged) Add a new image to the relevant `assets` folder to represent the item; the folder structure is not enforced but please try and keep it tidy
4. Edit the metadata (between the `---`) as necessary
5. Edit the content (after the `---`) as necessary; you can use [markdown formatting](https://www.markdownguide.org/cheat-sheet) in this section
6. 🎉 

## Example

To create a new `project` for _this_ project (how meta):

1. Copy `_content_templates/project.md` into `src/projects`
2. Rename the copied file to `ddi-pages.md`
3. Add `assets/projects/ddi-pages/screenshot.png`
4. Edit the metadata:
   ```yaml
   ---
   title: DDI Pages
   description: A Github Pages site to showcase the work of the DDI team at the Natural History Museum, London
   image: /assets/projects/ddi-pages/screenshot.png
   imageAlt: a screenshot of https://nhmuk.github.io/ddi
   email: data@nhm.ac.uk
   website: https://nhmuk.github.io/ddi
   leaders:
     - ginger-butcher
   people:
     - ginger-butcher
     - ben-scott
     - al-turner
   tags:
     - websites
   ---
   ```
5. Add content:
   ```markdown
   **Lorem ipsum** dolor sit amet, consectetur adipiscing elit, _sed do eiusmod tempor incididunt ut labore et dolore magna aliqua_.

   ![](/assets/projects/ddi-pages/projects-screenshot.png)

   Egestas egestas fringilla phasellus faucibus scelerisque eleifend donec pretium.
   ```
6. :tada:
   
   ![image](https://github.com/nhmuk/ddi/assets/23579762/871110fc-1fc6-43df-8156-00de8e6d86b5)

