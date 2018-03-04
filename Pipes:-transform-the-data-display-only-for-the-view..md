Pipes: transform the data display only for the view.


    <h2>{{ name | lowercase}}</h2>
    <h2>{{ name | uppercase}}</h2>
    <h2>{{ name | titlecase}}</h2>
    <h2>{{ name | slice:3:5}}</h2>
    <h2>{{ person | json}}</h2>

    <h2>{{5.678 | number:'1.2-3'}}</h2>



note: 1 represents integer 
         2 represents min decimal places
         3 represents max decimal places


    <h2>{{0.25 | percent}}</h2>
    <h2>{{0.25 | currency}}</h2>
    <h2>{{0.25 | currency: 'GBP'}}</h2>
    <h2>{{0.25 | currency: 'EUR'}}</h2>

    <h2>{{ date }}</h2>
    <h2>{{ date | date:'short'}}</h2>
    <h2>{{ date | date:'shortDate'}}</h2>
    <h2>{{ date | date:'shortTime'}}</h2>