# CS 255 System Analysis and Design Portfolio

**Shane Rake**
Southern New Hampshire University

This repo has two documents from my DriverPass work in CS 255:

- **CS 255 Business Requirements Document** (Project One)
- **CS 255 System Design Document** (Project Two)

## Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

DriverPass is a driver training company owned by Liam. He noticed a lot of people fail their driving test at the DMV, so he wanted a system where students could take online classes and practice tests, and also book on the road lessons with a driver. He wanted it all on the web through the cloud so he and his IT guy Ian wouldn't have to deal with servers or backups. Customers needed to be able to sign up, pick one of three packages, and book, change or cancel 2 hour lessons online, or call in and have the secretary do it. Liam also wanted to track who made or changed every reservation, download reports to Excel, and get updates from the DMV when rules change.

## What did you do particularly well?

I think I did a good job sticking close to what Liam and Ian actually said in the interview. Almost everything in my requirements and diagrams goes back to something they asked for, like the activity log for reservations, the different user roles, and not letting a driver or car get double booked. I also think my diagrams connect to each other well. The use case diagram shows Schedule Lesson including Assign Driver and Car and Log Reservation Change, and those same steps show up in my activity diagram, sequence diagram and class diagram.

## If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I'd go back and work on the class diagram. Some of the user subclasses like Secretary and Owner don't have many attributes, and I'd want to think more about what data each role really needs. I'd also add something for the online class content and maybe a Payment class, so it's clearer how the payment processor fits in instead of just having a payment token on the Customer.

## How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I went through the interview transcript and pulled out every time Liam or Ian said they needed something, then turned those into functional and nonfunctional requirements. From there I made sure each requirement showed up somewhere in the design. For example, Liam said he needs to know who made, canceled or changed a reservation, so that became the "log who booked it" step in my activity diagram and the ActivityLog class. It matters a lot because if you build something the client didn't ask for, or miss something they needed, it doesn't matter how good the code is. They won't use it, and you end up redoing a bunch of work.

## How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I like to start by really understanding the problem before I touch any code. Interviews and gathering requirements come first, then I organize them into a requirements document so I have something to check my work against. After that I like using UML diagrams, since each one shows a different side of the system. Use case diagrams show who does what, activity and sequence diagrams show how things happen step by step, and class diagrams show what the data looks like. In the future I'd keep using that mix of process and object modeling, and I'd check in with the client more often so they can catch anything I got wrong early.
