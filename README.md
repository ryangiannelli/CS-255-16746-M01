Ryan Giannelli
CS 255
Professor Howard Goodman
26 April 2026

Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a company started by Liam to help students prepare for their driving tests at the DMV. DriverPass wants to be a web-based system that lets customers sign up for training packages, take online practice exams, and schedule on-the-road driving lessons. The system also needed to support staff roles like the owner, secretary, and IT officer so they could manage accounts, reservations, reports, and packages. It had to be cloud-hosted and stay connected to the DMV for content updates.

What did you do particularly well?

I think I did well at translating the client's needs from the interview transcript into clear requirements. The business requirements document covered every point Liam and Ian brought up, and the UML diagrams in the system design document mapped directly to those requirements. I was thorough in making sure nothing from the transcript was left out.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revisit the class diagram and add methods to each class. Including them would give developers a clearer picture of what each class is responsible for. The Reservation class could have create(), modify(), and cancel() methods listed, which would make the transition from design to code easier.

How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I went through the interview transcript line by line and pulled out every requirement that was mentioned. Each one became either a functional or nonfunctional requirement in the business requirements document, which then drove the UML diagrams. Liam said he needed to track which customer is matched with a certain driver, time, and car. That became the Reservation class with its relationships to the Driver and Car classes. If you don't design around what the user actually needs, you end up building a system that nobody wants to use.

How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I start by understanding the problem before touching any diagrams or code. That means reading the requirements, asking questions, and making sure I know what the system needs to do before I decide how to build it. From there I work through use case diagrams to define the scope, activity diagrams to map out processes, sequence diagrams to show how objects interact, and class diagrams to define the structure. In the future I would also spend more time on behavioral state machines for complex objects and put more effort into prototyping the user interface early so the client can see something tangible sooner in the process.
