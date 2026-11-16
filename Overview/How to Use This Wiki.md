> TODO Mars will expand this with better instructions for wiki contributors

## 2026 Refactor and Wiki Structure

At the 2026 DiFX Developer's meeting, I refactored this wiki from its non-hierarchical state, hoping to make it a bit more navigable. But the implementation of wiki support on GitHub is limited and does not include subdirectories or pathed sub-pages, and puts everything at the top level after build regardless. This means that the layout of wiki files on disk may not reflect the hierarchy structure as is presented in the web interface, and that ToC and Index entries to link to new pages must be added manually. This could be automated with a GitHub Action or similar but I just haven't done that yet.

## Custom Sidebar

The custom sidebar is wiki-wide, with links relative to the homepage. It comes from the `_Sidebar.md` in the root directory, and can contain almost any markdown. I recommend using it to link to important, top-level and second-level pages, while leaving third-level pages and below to continue via intermediate wiki pages that have an index listing the full set of pages in that section.

## Missing Linked or Media Assets

I was told that this wiki was a migration and expansion of a wiki that originated on DocuWiki. Some links or references media appear to have been lost in that transition, even before I started moving things. But I was not around for that part, so I am unsure of further context.

> -- [Mars Buttfield-Addison](mailto:m.buttfield-addison@utas.edu.au)