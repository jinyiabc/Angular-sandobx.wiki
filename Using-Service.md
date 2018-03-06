Using Service 

1. ng generate service [name] 
2. app.module 

    register service through   
`       providers: [<name>],`
3. child component 
     Dependency Injection:  
`      constructor(private _employeeService: EmployeeService) { }`

4. child component 

  ngOnInit() {  
`      this.employees = this._employeeService.getEmployees();`
  }

   