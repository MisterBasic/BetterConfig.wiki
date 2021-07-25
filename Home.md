BlixateConfig is a configuration format made for developers. It allows easy configuration for Java projects, and is entirely Object-oriented!

# Sections (or Objects)
A section can be defined by `[` and `]`, for example: `[MySection]`
All properties between this section and another section, or the end of the file, are attached to this section.

Here is an example of how you could write out project information:
```py
[Project]
name; # Name of the project
author; # Who made the project
contributors; # Who helped make the project
version; # What version the project is on
```
If we define this to be a project, we can then add a new section defining a new project:
```py
[MyProject : Project]
name = "First Project!";
author = "Me!";
contributors = { "Me", "me", "oh yeah, me" };
version = 1.0; # Can also be a string if you wanted to use <Major>.<Minor>.<Patch>
```
# Properties
Properties are the useful bits of information. They contain information that we can use in our code.

We could also use them to create game save states. For example:
```py
[Player]
position = {1.2, 2.5};
inventory = { "M1911" };
```