Here are the peer-review for Group: 
Johan Landbris  
Jonas Mattsson 


Filip Rydberg
Kim Nilsson
Mathias Sundin
Workshop II by Johan Landbris & Jonas Mattsson
Peer Review
No information on how to run the source code. We found it problematic since we
had to download eclipse just to view the code.
Is the Architecture ok?
Modelview
separation is okay except, we found that Controller is used as Model
(Secretary.save() and Secretary.load()). Therefore the code does not fully follow
MVC.1
Is the requirement of a unique member id correctly done?
Yes, but we consider that it should be in the model.2
What is the quality of the implementation/source code?
Overall code is good, object oriented and easy to follow. The naming is self
explanatory.
Found some outcommented code in the secretary class but else than that we
couldn't find any dead code.
As a developer would the diagrams help you and why/why not?
The sequence diagrams are easy and understandable and therefore would help us
as developers.
The classdiagram contains some unnecessary functions that does not provide
relevant information for us. The class “Secretary” has a field in the code, but not in
the diagram (List <Member>). It is this field that is the association to Member.
Same thing goes for ConsoleSecretary
association, the field (s = new(Secretary)) in
“Console” is missing in the diagram.
What are the strong points of the design/implementation, what do you think is
really good and why?
The program works fine, we couldn't find any bugs except some regular expression
for SSN for example.
1 Larman C., Applying UML and Patterns 3rd Ed, 13.7 Guideline: The ModelView
Separation Principle
2 Larman C., Applying UML and Patterns 3rd Ed, 13.7 Guideline: The ModelView
Separation Principle
Filip Rydberg
Kim Nilsson
Mathias Sundin
What are the weaknesses of the design/implementation, what do you think
should be changed and why?
Not a userfriendly
application since there is no feedback to the user, example:
When you are done creating a member, you don't know if the member is registered
or not.
The console gets very cluttered since there are no console.Clear().
When we want to select a member we would like to see a userlist, so we know what
user we will select.
Do you think the design/implementation has passed the grade 2 criteria?
Yes. If you change save() and load() from controller to a model class. example:
RegisterDAL. In that way you would follow MVC more accurately.