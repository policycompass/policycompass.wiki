# Working with the Reference Pool

## Resolving Reference Pool IDs

The APIs of all services just deliver references (foreign keys) to entities of the Reference Pool. These references have to be resolved in the frontend to be human-readable. This can be done directly in the template with a respective Directive or within a Controller.

**Services**

The Services of the references have a cache enabled. So each individual reference will just be loaded once per page load. 
* Module: `pcApp.references.services.reference`
* Application Example: `$scope.metric.unit = Unit.getById($scope.metric_id)`
* Available Services: `Unit`, `Individual`
* Important: The `getById` helper function just returns a promise, as it is based on ngResource

**Directives**

* Module: `pcApp.references.directives.resolve`
* Application Example: `<span ng-if="metric.unit_id" resolve-unit id="metric.unit_id"></span></td>` - This will render the title of the unit. 
* Available Directives: `resolve-unit`, `resolve-individual`
* Important: Don't omit the `ng-if`, otherwise the value might not be rendered when passed to the directive