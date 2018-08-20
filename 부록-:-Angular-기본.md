# ngIf
> *ngIf : 조건문  
> 조건문이 true 가 되면 DOM 객체를 생성한다.  
~~~
<ion-item *ngIf="true">아이템</ion-item>
~~~


# ngSwitch
> [ngSwitch]="switch 값"
~~~
<container-element [ngSwitch]="switch_expression">
   <some-element *ngSwitchCase="match_expression"></some-element>
   <some-element *ngSwitchCase="match_expression"></some-element>
   <some-element *ngSwitchCase="match_expression"></some-element>
   <some-element *ngSwitchDefault="match_expression"></some-element>
</container-element>
~~~


# ngFor
> *ngFor : for 구문, forEach 구문처럼 쓰인다.
~~~
<element *ngFor="let-item of items; let-i=index">
<
~~~