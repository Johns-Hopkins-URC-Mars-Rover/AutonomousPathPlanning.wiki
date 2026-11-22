# Publishing the Wiki

These Markdown files are prepared for the repository's GitHub Wiki, which is a separate Git repository from the source repository. Updating `README.md` does not update the Wiki.

GitHub's official guide explains that a Wiki can be cloned, edited, committed, and pushed like any other repository: [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

## First-time setup

1. On GitHub, enable the repository Wiki if necessary.
2. Create the initial `Home` page through the web interface. GitHub requires an initial page before the Wiki Git repository can be cloned.
3. Clone it next to the source workspace:

   ```bash
   git clone \
     https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning.wiki.git
   ```

## Copy these prepared pages

From the source repository root:

```bash
cp wiki/*.md ../AutonomousPathPlanning.wiki/
cd ../AutonomousPathPlanning.wiki
git status
git diff --check
git add .
git commit -m "Document rover architecture, setup, and navigation stack"
git push origin master
```

Check the Wiki clone's current branch with `git branch --show-current`; use that branch in the push command if it is not `master`. Only changes pushed to the Wiki's default branch become live.

`_Sidebar.md` and `_Footer.md` are special filenames used by GitHub to render wiki-wide navigation and a footer. See GitHub's [sidebar/footer documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).

## Maintenance workflow

When code changes:

1. identify affected wiki pages in the PR;
2. update commands, topics, parameter values, and architecture rationale;
3. link to the exact source file and authoritative upstream documentation;
4. mark field values as measured, estimated, or default;
5. distinguish active, optional, and archived components;
6. test commands on the target ROS distribution before publishing.

The source repository and Wiki have independent histories. A code PR cannot automatically modify the Wiki unless CI or a separate publishing step is added.
