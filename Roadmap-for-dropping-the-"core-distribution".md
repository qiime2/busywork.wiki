# Goal
To generate a "master"/"meta" environment file which contains _all_ plugins. This file can then have dependencies removed as part of an install wizard. The install wizard will likely look like you are adding things, but the internal process is removal of packages that are already known to work together.

This avoids situations where conda creates a novel and incompatible package resolution which we cannot test ahead of time. This also gives everyone a shared environment with which they can target development, and allows us to track dependency changes in a more principled way.

# Assumptions
To be involved as a core-compatible plugin, the repository structure should match our current CI system. This could be relaxed later, but we don't expect to relax this constraint.

Train releases will continue to exist as they currently do.



# Background Resources
These resources are updated on some schedule or condition, and represent data necessary to perform the process.

 **a.** Set of core-compatible plugins and associated repo-data

 **b.** Set of all non-plugin dependencies associated with all of 'a', this structure is nested

 **c.** Set of all versions associated with all of de-duplicated and flattened 'b'

# Process
There are three phases to generating this environment file: collection, resolution, and verification. The entire process is called a trial. Trials are sequential and grouped under a namespace called a mission. Each train release is considered a mission. Other examples of missions would be "updating pandas to version X", or "update plugins for new plugin API". A successful trial results in a new environment file which is a published artifact of a mission.

An install wizard would be most interested in the published environment files relating to a given release mission.

During this process, plugins may be disqualified from the trial, this is not necessarily a failure of the trial. This implies that different release missions may have different sets of plugins depending on developer availability to maintain them. A good install wizard should reflect this fact in some way.

### Collection
During collection, the set of all dependencies (b) is used alongside the versions available (c) to identify the maximum possible^1 version of each dependency in every plugin. This requires that versions can be compared. By default we assume PEP 440 compatibility, but manual ordering should be supported as necessary (order by publication could result in patch releases being in the wrong order). 

Then the dependencies of each plugin are intersected on shared dependency name. If a plugin has a lower version identified from the previous step, then it is disqualified from the trial. This information is stored for later reporting. 

The final set of dependencies and maximum versions is used in the next step.

Note 1: maximum possible is subject to manually defined amendment. Amendments are persistent modifications to the environment versions and are scoped to a single mission.

### Resolution
During resolution, we attempt to have conda solve for the set of exact maximum versions and packages from the previous step. We expect this to succeed more often than it fails, but failure is expected. 

In the event of failure, the entire trial fails, and a report should be generated immediately. Human intervention is then required, wherein maintainers may create an amendment and start a new trial, or they may wait, supposing that the conflict will resolve itself upstream shortly.

In the event of success, some amount of automated testing of dependencies should be attempted. In the event of failure, the entire trial fails as above. In the event of success, this environment is stored as a file and used to validate plugins which have not been disqualified for the current trial.

### Validation
During validation, the unit-tests of every plugin not disqualified is performed inside of the resolved environment. This may involve installing plugin-dependencies as necessary. It is expected that versions and dependencies will not change at any point during the installation. If the tests pass for all plugins, then the trial is considered a success. Otherwise the trial fails, and a report should be generated.

### Mission report
There should be a general report indicating which plugins are currently disqualified, what amendments are currently made, what trials have been run, and the latest validated environment (should one exist).