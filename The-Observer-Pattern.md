#2. The Observer Pattern

## Introduction

Observer pattern is used when there is one-to-many relationship between objects such as if one object is modified, its 
dependent objects are to be notified automatically. Observer pattern falls under behavioral pattern category.

## Implementation

Observer pattern uses three actor classes. Subject, Observer and Client. Subject is an object having methods to attach and 
detach observers to a client object. We have created an abstract class Observer and a concrete class Subject that is extending class Observer for you.

ObserverPatternDemo, our demo class, will use Subject and concrete class object to show observer pattern in action.

## To make use of this pattern, we have made it easy for you. 

1.Create a class  that extends the Observer class in the below namespace

     EonConsulting/JAVASTENCIL/tree/master/src/main/java/za/co/unisa/observerObjects

2.Make sure you have a constructor inside the class you created, which has a parameter subject of data type Subject. Within that constructor call the method  attach(). The constructor should look like this ….

    public observerObject(Subject subject) {
                           this.subject = subject;
                           this.subject.attach(this);
                                           }

3.Call the update() method.

## Using the pattern

Now, create the object like you would any other.

    Subject subject = new Subject();
        new observerObject(subject);

To attach the observers you wish to call you can use the below code.

          this.subject.attach(this);

And finally, when you would like to call the observers, go ahead and execute the following line of code:

    public void notifyAllObservers(){
          for (Observer observer : observers) {
             observer.update();
          }
       } 	
