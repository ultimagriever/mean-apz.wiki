# It seems to me that I've created just a static web page. What now?

For starters, let's remove that `h1` tag and its contents from our `ng-view`. That tag should have no content at all. Instead, we're going to inject components into it.

## The app.js file

This will be the **sole** exception to what I will call the Gulp rule: this JavaScript code will be separated from the files that will be concatenated and, for that reason, will be included separately in our `index.html`. This is because the `app.js` will contain code written by _you_, the application developer, not third parties. It should make the application more maintainable and codeable than if we had to `gulp` for every single alteration, or if we had to keep a `gulp watch` task running at all times and concatenating everything all over again. Not saying it's useless, but its use is more recommended when we have lots of files to include and maintain, which is far away from being our case.

    cd public/js
    vi app.js

In the first line, I'll configure my AngularJS module as described below:

    angular.module("employeesApp", ['ngRoute'])

where `ngRoute` is a dependency to my `employeesApp` app. Note that I'm using here the same name as I used in the `ng-app` directive in `index.html`. This is the core of our front-end logic, where all configuration (including routes), AngularJS controllers and custom directives will be declared and implemented.

For starters, let's configure our routes.

    angular.module("employeesApp", ['ngRoute'])
      .config(function($routeProvider) {
        $routeProvider
        .when("/", {
          templateUrl: "list.html",
          controller: "ListController",
          resolve: {
            employees: function(Employees) {
              return Employees.getEmployees();
            }
          }
        })
        .when("/new/employees", {
          controller: "NewEmployeeController",
          templateUrl: "employee-form.html"
        })
        .when("/employees/:employeeId", {
          controller: "ViewEmployeeController",
          templateUrl: "employee.html"
        })
        .when("/edit/employees/:employeeId", {
          controller: "EditEmployeeController",
          templateUrl: "employee-form.html"
        })
        .otherwise({
          redirectTo: "/"
        });
      })
    
These routes indicate which template should be injected into `index.html`'s `ng-view` container. This means we'll have a `list.html` file, an `employee.html` file and an `employee-form.html` file.

Let's have them all created.

### list.html

    vi list.html

    <div class="row">
        <div class="col-md-6">
            <h2>Employees</h2>
        </div>
    </div>
                                                    
    <div class="container">
        <table class="table table-hover table-responsive">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Age</th>
                    <th>Job</th>
                    <th colspan="3" style="text-align: center">
                        <a style="margin-top: 20px;" href="#/new/employees" class="btn btn-default"><span class="glyphicon glyphicon-plus"></span> Criar Novo</a>
                    </th>
                </tr>
            </thead>
            <tbody>
                <tr ng-repeat="employee in employees">
                    <td>
                        {{ employee.name }}
                    </td>
                    <td>
                        {{ employee.age }}
                    </td>
                    <td>
                        {{ employee.job }}
                    </td>
                    <td>
                        <a ng-href="#/employees/{{employee._id}}"><span class="glyphicon glyphicon-search"></span></a>
                    </td>
                    <td>
                        <a ng-href="#/edit/employees/{{employee._id}}"><span class="glyphicon glyphicon-edit"></span></a>
                    </td>
                    <td>
                        <a href="#/" ng-click="deleteEmployee(employee._id)"><span class="glyphicon glyphicon-delete"></span></a>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
    
### employees.html
