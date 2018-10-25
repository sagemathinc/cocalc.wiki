## I added someone by mistake as a collaborator to a project I'm using to manage a course and now they are a collaborator on every student project. How do I remove that person as a collaborator from all the student projects?

Here is how you can remove a collaborator from the student projects in a .course file:

1. Remove collaborator from the project with the .course file.
1. Change `Collaborator policy -- Allow arbitrary collaborators` in course config to NOT be checked. *WARNING: this will remove collaborators from all student projects other than the student and instructors.*
1. Close the .course file.
1. Open the .course file.

![](images/collab-policy-2.png)

Note: if `Allow arbitrary collaborators` was enabled as a workaround for deleted student accounts, then the method above should not be used. Instead, the unwanted collaborator must be removed manually from each student project. For more information, see [CoCalc issue #3243](https://github.com/sagemathinc/cocalc/issues/3243).
