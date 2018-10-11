Components are organized as follows:

* `Root`
  * `App`
    * `static_pages`
      * `NavBar`
      * `root.html.erb`
      * `Footer`

Components render in root.html.erb

* `/`
  * `Splash`

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/projects/new`
  * `ProjectForm`

* `/projects`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/projects/:projectId`
  * `ProjectShow`
  * `CommentIndex`
  * `CommentIndexItem`
  * `CommentForm`
  * `TagIndex`
    * `TagIndexItem`
  * `StepIndex`
    * `StepIndexItem`

* `/projects/:projectId/edit`
  * `ProjectEditForm`


