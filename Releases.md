Document describing the issue management and releases for compiler developers.

# Stable and Unstable Releases

Even numbers are **stable** releases: 3.0, 3.2, 3.4. They can be updated if we find that there is important regression or bugfixes (3.0.1, 3.0.2, etc.) We make Release Candidates builds before making a final release.

Odd numbers are **unstable** releases: 3.1, 3.3, 3.5. They represent the current state of GIT dev and the ongoing work towards the next stable. We can make several unstable releases as we progress towards the next stable (3.1.1, 3.1.2, etc.).

# Issue management

Issues can be managed using GitHub or http://huboard.com (recommended)
When a new issue is created, we must assign it to someone and to some release ASAP.

If you get assigned an issue that is outside of your skill range, reassign it to the proper person.

The assigned release depends on the following rules:
* Let's assume that we are currently working on 3.1.0
* Every feature request should be assigned to the next stable (3.2) or the one after that if it's a long term work (3.4)
* By default bug fixes should be assigned to next unstable 3.1.1
* If it's a regression or an urgent bug, it can be assigned to 3.1.0. The definition of urgent bug is one or several of the following: no possible workaround, "show-stopper" bug, potential large user base involved, Haxe Foundation partner request, Nicolas say-so
* After we release 3.1.0, we examine 3.1.1 and 3.2 issues and choose to either move them to 3.3.0 (post stable release) or to 3.1.1 (next unstable) or event to 3.4 for postponed feature requests
* We can then start working on 3.1.1 with the same rules, until 3.2 is empty
