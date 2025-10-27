# CS-230-Portfolio
A repository to house projects I've worked on throughout my degree at SNHU.

Summary of The Gaming Room Client and Software Requirements

The Gaming Room Client, The Gaming Room, commissioned Creative Technology Solutions (CTS) with the task of restructuring their existing Android-only game, Draw It or Lose It, into a cross-platform, web-capable application. The aim was to make the game browsable on desktop, tablet, and mobile browsers. The software design was required to support multiplayer with one game instance running per time, real-time guessing and drawing via WebSocket connections, and storage of data for teams, players, and puzzles. The system also required unique game and team names, secure data handling, and horizontal server scaling.

What Was Done Well

The documentation clearly defined the technical needs and constraints of the project. The domain model and system architecture sections were especially good, showing how inheritance, encapsulation, and composition would structure the game logic. The design also showed how to maintain only one active game instance and ensure fairness and performance with distributed locks and database-level constraints.

Strengths of the Design Document Process

Working on the design document demystified how everything was going to talk before a single line of code was even written. It provided an unambiguous definition of how business requirements should be mapped into technical solutions. Laying down the domain model and constraint rules early permitted the backend architecture to plan more easily and ensured that scalability, security, and user experience were considered from the early stages.

Revisions and Improvements

If I were to redo one part of the document, I would revise the System Architecture View section by adding a simple diagram to give a visual representation of how the server, client, and database work together. This would simplify it for stakeholders who are not technical to comprehend the architecture. I would also include more details regarding future scalability, such as the ability to support multiple instances of games simultaneously.

Understanding and Implementing User Needs

User needs were translated into accessibility, equity, and performance. The design focused on the access of the game on different devices with stable performance. By limiting repeat names of games and teams, providing real-time interaction, and prioritizing fairness through data integrity, the design responded directly to the users' expectations. User needs should be kept in mind while designing software because it will make the final product interactive and usable, keeping the client's fantasy intact without compromising on technical feasibility.

Approach to Software Design

Software design was approached systematically by breaking down requirements into manageable units. Development was informed by methods such as domain modeling, design patterns (Singleton and Repository), and system analysis. In the future, I would continue to employ systematic design documentation and modeling tools such as UML diagrams and container architecture design. These techniques offer clarity, maintainability, and scalability to future software projects of comparable complexity levels.
