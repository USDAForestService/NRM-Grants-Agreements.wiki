# Welcome!

This repo contains documentation describing our collaboration with the United States Forest Service (USFS) focused on their Grants & Agreements (G&A) program. The wiki is designed to help the project team keep track of the overall project goals, progress to date, and learnings as we work. It is also intended to be a project landing page where stakeholders can access important and up-to-date project information.

# Background

The NRM G&A application was state of the art when it was first built more than 15 years ago. In the past decade, the information technology industry’s attitude to services and needs has changed drastically. NRM has engaged [18F](https://18f.gsa.gov/) to **recommend a path forward** for an NRM G&A application that uses modern platforms and is more tailored to users’ needs. 

NRM’s G&A application has a user base of thousands of staff from the Office of Grants and Agreements (OG&A) and throughout the Forest Service. In our research, [we observed](https://docs.google.com/document/d/1p5q635ds7WN5LUA9E6S3Ylm_J5aG0vkCl-WmKbpLotI/edit#heading=h.tg0ibqef84tf) that users spend substantial time dealing with software problems that could be fixed with a more user-centered design.

## Current state

The current application is a database-backed web application running on an Oracle ADF technology stack. This technology stack is the result of past technology modernizations. Oracle ADF will leave Premier Support with Oracle in August 2022 and transition to Extended Support through August 2025. 

NRM and the Forest Service CIO overall are in the process of modernizing their applications to get away from a vendor-dependent technology stack. This effort is solely a technology update; it will not change the user experience of the application. For the past two years, Forest Service’s Office of Grants and Agreements has been planning to migrate NRM’s application onto shared software provided by the USDA called ezFedGrants (eFG). However, USDA has jettisoned plans to offer that service to any new agencies, including the Forest Service.

## Future state 

After conducting research and analysis in the Path Analysis phase, 18F recommended that USFS **incrementally rebuild the G&A application**. This choice means building a new, modern application with open-source technology on top of the existing database, piece-by-piece using small vendor contracts with an ongoing, intensive product management role for NRM and OG&A.

This option is the least expensive, least risky and quickest path to deploying quality software that delivers value to Forest Service users and the business. It meets the greatest number of priorities across different parts of the organization. It’s also aligned with organizational direction toward modern technology practices, and can lead the broader agency in modernizing other applications that are nearing their end of life. 

## Next steps

During the Experiment & Iterate (E&I) phase, 18F will work with USFS to chart a path forward to rebuild the G&A application, which will include:

* User research and developing user stories
* Identifying a first slice of the application (a workflow, a process, a section of the application) that could be rebuilt
* Product framing and roadmapping
* Technical prototyping
* Acquisition planning
* Product Owner coaching

***


# Overarching G&A problem statement

We have observed that current processes…
* Are often opaque to G&A users and cooperators
* Produce inconsistency, delays, difficulty getting information, and confusion for staff and cooperators
* Are error-prone; errors are costly and time-consuming to fix
* Software, architecture, contract and funding constraints make it difficult to serve users and respond to new policies
* Diffuse accountability and responsibility for delivering IT 
* Are out of alignment with organizational goals to expand adoption of modern software practices

Which causes...
* wasted effort
* funding delays
* lost opportunities
* employee and cooperator frustration
* failed modernization attempts
* uncertainty on what to do next

# Topline

As we continue to learn more about users, the current technology and acquisition landscape, and about USFS, we have documented our observations. This is a high-level summary of what’s stood out to us after the research and conversations we’ve had so far with Forest Service civil servants and contractors. We’d like to share these early observations to help bring you along in what we’re learning as our research progresses. We still have more research to do so some of these ideas may change as we learn more.

### Observations about users
1. The current system relies heavily on people to make sure everything is done right.
2. People spend a lot of effort searching for basic information they can trust.
3. It’s easy to make errors, and errors are incredibly time and labor intensive to diagnose and fix.
4. The design of the current tool matches the structure of the database, but not users’ mental model.
5. G&A users don’t trust NRM to give them what they actually want.

### Observations about the current technology
6. There is a high cost in licenses and support to run the legacy system.
7. The data involved is manageable in size.
8. The G&A application has been evolved multiple times successfully in the past.
9. The modernization process that is currently underway is very risky, but it may deliver some benefits.
10. It isn’t possible to run the current Oracle ADF application on the NextGen database.
11. The FS OCIO may not be ready for modern architectures.
12. Until the NRM Grants and Agreements development team starts using GitHub as intended, they will see little benefit, and may even make things harder for themselves.

### Observations about acquisition
13. The Department of Agriculture IT Support Services (DAITSS) Blanket Purchase Agreement (BPA) may be required for software development services.
14. The vendor pool will be limited if the DAITSS BPA is required.

### Observations about the organization
15. Any path forward requires collaboration among NRM, CIO, OG&A, and the USDA OCFO. These groups will need to align on a shared goal.
16. There seem to be different ideas on who actually has the authority to make decisions, who will own the long-term vision and who can lead toward a shared goal.

# User journey

We’ve created a [journey map](https://app.mural.co/t/gsa6/m/gsa6/1610580999855/9f161bea82281600877df237c7ff2730d277f4a4) based on our research so far. This will continue to evolve as we conduct more user research. It focuses on four key roles during the phases of planning, awarding, and executing grants and agreements.




