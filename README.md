# 8-2-Journal

DriverPass Project:

**Briefly summarize the DriverPass project, the client, and the system design:** DriverPass is a company founded to address the high student failure rate on DMV driving license exams by offering online practice tools and on-road training. The client wanted a comprehensive, web-based system to replace disjointed tracking methods with a centralized platform capable of managing customer accounts, scheduling lessons, tracking online test progress, coordinating trainers and vehicles, and integrating updates directly from the DMV. 

**What did you do particularly well?** The translation of client operational challenges into structured functional and nonfunctional requirements was executed thoroughly, alongside establishing clean relational links and role-based access control across the UML architecture diagrams.  

**If you could choose one part of your work on these documents to revise, what would you pick? **
How would you improve it? The handling of offline synchronization constraints could be expanded; rather than purely restricting modifications to active online states, introducing a local caching mechanism with conflict-resolution protocols would make the system more resilient to intermittent connection drops.

**How did you interpret the user’s needs and implement them into your system design? ** 
Why is it so important to consider the user’s needs when designing? User needs gathered from interview transcripts were mapped directly into distinct actor roles (Customer, Secretary, Driver, IT Officer, Owner) and specific functional capabilities, such as automated reservation logging and role-restricted interfaces. Considering user needs is vital to ensure the final software actually resolves operational bottlenecks, provides intuitive navigation, and supports the specific workflows of each stakeholder. 

**How do you approach designing software? ** 
What techniques or strategies would you use in the future to analyze and design a system? Software design is approached by systematically gathering requirements, defining clear boundaries and constraints, and translating business logic into visual models such as UML use case, activity, sequence, and class diagrams. Future system analysis will continue to rely on structured diagramming tools, iterative requirement validation, and comprehensive scheduling techniques like Gantt charts to keep development aligned with project goals
