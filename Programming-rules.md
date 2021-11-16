# General Rules
* Always use getters and setters:
   * Because they allow you to add behavior.
   * So there is only a single access point.
   * Always private attributes.
* Place the author information of the code of each file at the top of each file (as a comment).

# Controller rules
* Never echo from controllers.
* Always inherit from Controller.
* Validations not in controller. Validations in model:
  * So I always validate from the same place.
  * When I have different controllers that need to validate the same class, it is better that the validations are only in the model.

# Model rules
* Always define setters and getters.
* Always put a comment indicating the attributes of the class.
* Always inherit from Model.
* Model name always in singular.
* Add field validation method that must be called before creating each model.

# Rules seen
* Always use .blade.php files.
* Never mix PHP with HTML.
* Always inherit from layouts/master.blade.php.
* Use all methods available in the view. Do not always fall back to the controller, unless it significantly affects performance.
* Do not load model instances dynamically (in runtime) when it is not necessary:
  * Several instances of a model A are needed in the view, and its instances of another associated model B are also needed.
  * From the controller only all the instances of model A are loaded, but not those of B.
  * This causes the view to have to make transactions with the DB to load the instances of B associated to the instances of B.
  * This is solved by loading the instances of B together with those of A from the controller to be sent to the view.

# Migration rules
* Migration file names with always correct dates.
* Names of tables in databases always in plural (models always in singular).

# Rules routes
* Every route must be associated to a method of some controller.
* Always follow the same format of the first routes. Maintain uniformity.

[Home link](https://github.com/ajospino/TechSavies/wiki)
