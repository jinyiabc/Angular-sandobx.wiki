component interactive

a) From parent to child

1. parent component =>  public name = "Vishwas";
2. parent html=>  

<app-test [parentData]="name">
</app-test>
3. child component =>       @Input() public parentData;  
       
or 

@Input('parentData') public name;


4. child template => 

    <h2>
      {{"Hello " + parentData}}
    </h2>
b) From child to parent

1. child component:     a)  @Output() public childEvent = new EventEmitter<string>();
   b)
  fireEvent(){
    this.childEvent.emit('Hey Codevolution');
  }


2. child template:     <button (click)=fireEvent()>Send Event</button>
3. parent template: <app-test (childEvent)="message=$event"></app-test> 

       <h1> {{message}}</h1>
4. parent component:   public message = "";
