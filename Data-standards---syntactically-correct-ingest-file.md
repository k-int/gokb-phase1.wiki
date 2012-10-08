
A logical GoKB syntactically correct ingest file is a tuple oriented file listing properties that represent the presence of a title instance in a package and given a platform.

Each row must declare a single relation of a title instance, package and platform

-note- this requirement means refine statements will sometimes need to pivot or to break out repeating values into multiple rows.


Each entity is referenced by a globally unique reference identifier

Rows may provide contextual information for each of these entities to bootstrap new rows


Rules for identifiers

Title Instance

Package

Platform

