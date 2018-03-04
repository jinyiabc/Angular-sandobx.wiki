Routing2:Wildcard routes and Redirecting routes

1. create new component - page not found
2. app-routing.module

import {PageNotFoundComponent} from './page-not-found/page-not-found.component.ts';
…  …
       {path:'**',component:PageNotFoundComponent}  
   
      // should be last one.


Redirecting Routes
    {path:'',redirectTo:'/departments',pathMatch:'full'},

