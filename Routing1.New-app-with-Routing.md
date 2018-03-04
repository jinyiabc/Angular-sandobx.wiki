Routing1.New app with Routing

1.New app with Routing
 ng new <name> —routing    // — routing: set to true

2.create new components

ng generate component <name> -it -is  

                  // -it: inline template
                     -is: inline style


3. index.html
  <base href="/">
<!-- the base URL to use for all relative URLs contained within a document. -->

4. app-routing.module

import { EmployeeListComponent } from './employee-list/employee-list.component';
import { DepartmentListComponent } from './department-list/department-list.component';

const routes: Routes = [
{path:'departments',component:DepartmentListComponent},   {path:'employees',component:EmployeeListComponent} ];
…  ….
export const routingComponents = [DepartmentListComponent,EmployeeListComponent]

5. app.module

import { AppRoutingModule, routingComponents } from './app-routing.module';

import { EmployeeListComponent } from './employee-list/employee-list.component';
import { DepartmentListComponent } from './department-list/department-list.component';

@NgModule({
  declarations: [
    AppComponent,
    routingComponents
  ],
… …

6 app.component.html

<nav>
    <a routerLink="/departments" routerLinkActive="active">departments</a>
    <a routerLink="/employees">employees</a>
</nav>
<router-outlet></router-outlet> 
 <!— adde automatically—>