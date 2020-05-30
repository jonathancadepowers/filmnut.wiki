# Metaprogramming Concerns

Many of the objects supported by the application are remarkably similar with respect to their data structures, controller needs, and front-end layout/design. For example, within the application a `Film` has only minimal differences from a `Book`. As a result, the application employs many meta programming and DRY techniques to prevent significant code duplication when handling similar objects, including:

* Similar objects have controllers that inherit from `StandardItemController` instead of from `ApplicationController` (note that `StandardItemController` itself inherits from `ApplicationController`).

* Defined within `StandardItemController` are generic (and in some cases polymorphic) actions which perform standard CRUD operations. All of the similar objects leverage/inherit these generic actions (often using `super`), instead of defining their own.

* `StandardItemController` defines `layout "admin”`. Some of the individual actions associated with the similar objects override this layout, instead of pointing to the `main` layout. Both of these layouts are defined later in this article.

* `StandardItemController` sets `before_action :authenticate_user!`, which causes most of the actions within the similar object controllers to challenge users for authentication. Any of the actions that override the `admin` layout within these controllers are also configured to skip authentication (via a call to `skip_before_action :authenticate_user!`).

* The following is a list of similar objects whose controller inherit from `StandardItemController`: `BlogPosts`, `Books`, `Films`, `TvShows`, `Users`.

* Many of the similar objects use partials to prevent ERB duplication.

* Any similar object that accepts admin-initiated instance creation and instance updating leverages a partial named `_form`. Each object’s `new` and `edit` views render `_form` instead of sharing duplicate form code.

* Any similar object that contains an admin-only `index` view calls `render "application/standard_item_index”`. This one generic partial — which is shared across many separate `index` views — provides a standard, table-based HTML/CSS template for listing standard objects. Since each similar object’s “index” page is essentially identical, this prevents the need to write duplicate code for each one.

# Layouts

* `admin`: Used by all actions that deal with administrative pages which require authentication to be accessed.

* `main`: Used by all actions that deal with end-user pages that do not require authentication to be accessed.

* `application`: Rails’ default layout, which is largely not being used.

Primary Stylesheets:

* `application.scss`: Rails’ default stylesheet, which contains styling that should apply to all pages.

* `layout_admin`: Inserted into the `admin` layout. Contains styles for all administrative pages.

* `layout_main`: Inserted into the `main` layout. Contains styles for all end-user pages.

# Conventions

## Action Names

### Admin-Only Actions

* `index`: Lists many instances to an admin.

### End User-Only Actions

* `show`: Displays a single instance to an end-user.
* `all`: Displays many instances to an end-user.

### User Type Neutral Actions

* `new`: Shows a user a blank form that can be used to create a new instance.
* `create`: Processes the submission of the corresponding `new` action, creating a new instance with the user's submitted property values.
* `edit`: Shows a user the properties of an existing instance and allows him/her to enter updated property values.
* `update`: Processes the submission of the corresponding `edit` controller, updating an existing instance with new property values.
* `destroy`: Deletes an existing instance of an object.

## Other

* No `content_for` declarations should appear directly within a partial. These declarations should always appear within the view that calls the partial.

# Reminders

* After a new controller is created, you must add it to the precompile list in `config/initializers/assets.rb`. This is necessary because all of the application's layouts have been configured to auto-load controller-specific stylesheets (e.g., when the `films_controller` is hit by a user, the corresponding views know to load the `/stylesheets/films.scss` stylesheet). This approach only works if each individual controller to the precompile list.
* Whenever adding a new "standard item", add it to the to the `nice_controller_name` method (stored in `standard_item_helper.rb`). Failure to do so will result in the "flash" message that appears upon CRUD actions to contain a missing noun (e.g., `The new ______ was added.`).