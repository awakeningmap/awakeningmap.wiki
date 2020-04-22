The Awakening Map project is based on Elgg 3: https://elgg.org/about/download

Official Elgg documentation: https://learn.elgg.org

The customizations are implemented through a variety of community and custom plugins.

Many plugins are from the hypejunction suite of plugins https://hypejunction.readthedocs.io/

Custom plugins are prefixed with the name `awakening_` and are maintained within this repository.  Community plugins are maintained in their respective projects and included in this project via composer.

Contributing
===============

Contributions are welcome by anyone interested.  A few technical rules are in place for the sanity of the project.

1. Customizations must be made within the custom plugins in the `/mod` directory.
2. Bugfixes and enhancements to features of community plugins must be contributed back to the original project and pulled in through a new release of that plugin.  We are not creating forks of active community plugins.
3. Customizations to community plugins may be included custom plugins using hooks/events/actions/view overrides. Any time a custom plugin requires a community plugin to be installed it must list that as a dependency in the manifest.xml
4. Contributions will be reviewed for code quality and general approach prior to inclusion into the project.  Revisions may be requested before a contribution is to be accepted.

### Code Contributions
Code contributions must be submitted in the form of a Pull Request with a concise descriptive title, and a more descriptive message that links to the ticket it fixes/enhances (if applicable).

Please keep code clean, readable, and documented where non-obvious.  Pull requests will be reviewed by the technical team prior to merging, changes may be requested.  This is not to be taken as an insult or criticism, we simply want to keep everything as clean and manageable as possible going forward.

When working on issues/tickets please only submit one PR per issue/ticket.  This keeps the history clean and keeps pull requests smaller and more concise.  Reviewing a large commit that spans multiple issues can be time consuming, and an issue with one area of the PR holds up all of the rest.  Most developers should be familiar with this workflow.  Clone the repo, create a branch, make your changes, create the PR.  Create a new branch for another issue, make changes, create the PR.

People new to code contributions should feel welcome to reach out for assistance getting started.  We can even point you to some of the easier tickets to work on to help get you up to speed.