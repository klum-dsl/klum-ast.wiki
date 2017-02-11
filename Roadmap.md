# Targeting 1.0
We are slowly approaching the 1.0 release, this means a lot of API clean up, which sadly means some incompatible changes. See
the CHANGES.md and the Issues for more details.

The goal is to stabilize the API and prune experimental features before releasing 1.0. Backward compatibility for pre 1.0
versions is in our focus, but not our main goal.

Config-DSL will also be renamed a get some additional companion tools. Whether this renaming also means a coordinate
(likely) and / or a package name change (possible) remains to be decided.

Future plans:

- Map keys should not be restricted to Strings (esp. enums would be useful)
- Eclipse dsld
