### HTTP2: HTTP err handling

>1. service 

`import 'rxjs/add/operator/catch';`  
`import 'rxjs/add/observable/throw';`  

`      return this.http.get<IEmployee[]>(this._url)`
                      `.catch(this.errHandler);`

`  errorHandler(error: HttpErrorResponse){`
    `return Observable.throw(error.message || "Server Error");`
  `}`

>2. component

`@Component({`
  `selector: 'employee-detail',`
  `template: `  
    `<h2>Employee Detail</h2>`  
    `<h3>{{errorMsg}}</h3>`  
`…  ….`  
  `public errorMsg;`  


`  ngOnInit() {`  
      `this._employeeService.getEmployees()`  
        `.subscribe(data => this.employees = data,`  
                  `error => this.errorMsg = error);`  

  `}`