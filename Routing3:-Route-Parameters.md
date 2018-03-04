Routing3: Route Parameters

0. Department-detail.component
       ng g c <name>
1. App-routing.module
import {DepartmentDetailComponent} from './department-detail/department-detail.component'

    {path:'departments/:id',component:DepartmentDetailComponent},

… …
export const routingComponents = [
    DepartmentListComponent,
    EmployeeListComponent,
    PageNotFoundComponent,
    DepartmentDetailComponent
    ]


2. Department-list component 

import { Router } from '@angular/router';


template:
        <li (click)="onSelect(department)" *ngFor="let department of departments">

    departments = [
      {"id": 1, "name": "Angular"},
      {"id": 2, "name": "Node"},
      {"id": 3, "name": "MongoDB"},
      {"id": 4, "name": "Ruby"},
      {"id": 5, "name": "Bootstrap"}
    ]

  constructor(private router:Router) { }

  onSelect(department){
      this.router.navigate(['/departments',department.id]);
  }

Note: Now click on department then navigate to router. eg. departments/1 

3. app.module

import { DepartmentDetailComponent } from './department-detail/department-detail.component';

@NgModule({
  declarations: [
    AppComponent,
    routingComponents
  ],



4. Department-detail.component

import { ActivatedRoute } from '@angular/router';

  template: `
    <h3>
your selected department with id = {{departmentId}}     
    </h3>
  `,

… ….
    public departmentId;

  constructor(private route: ActivatedRoute) { }

  ngOnInit() {
      let id = parseInt(this.route.snapshot.paramMap.get('id'))
      this.departmentId = id;
  }

Note: define detailed component