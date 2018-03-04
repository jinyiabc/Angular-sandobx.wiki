Angular Cli

1. ng new <app name>
2. cd <app name>
3. ng serve
4. ng generate component [name]  => ng g c [name]

Directive:
a) ngIf:

    <div *ngIf="displayName; then thenBlock; else elseBlock"></div>
    <ng-template #thenBlock>
      <h2>
        then display
      </h2>
    </ng-template>
    <ng-template #elseBlock>
      <h2>
        else hidden
      </h2>
    </ng-template>

b) ngSwitch

    <div [ngSwitch]="color">
        <div *ngSwitchCase="'red'">You picked red color</div>
        <div *ngSwitchCase="'blue'">You picked blue color</div>
        <div *ngSwitchCase="'green'">You picked green color</div>
        <div *ngSwitchDefault>Pick your preferred color</div>
    </div>
…   …
  public color = "red";


c) ngFor

    <div *ngFor="let color of colors; index as i“>
        <h2>{{i}}{{color}}</h2>
    </div>
… …
  public colors = ["red","blue","green","yellow"]

