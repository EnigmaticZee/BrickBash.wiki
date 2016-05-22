## Executive Summary
This document outlines the development process of the game BrickBash. The document has the technical architecture that team chooses to follow along with the reasoning for the decision. It also has the in-scope and out of scope functionality for the game. It clearly states the release plan the team has chosen for the project along with the dates for sprint 1 and 2. Furthermore, the document discusses the risk management plan the team has come up with where they identified risks that were most likely to occur during the development of the project. 

## Problem

This group is committed to providing small games for the casual players which can be played during a short break. Casual gamers do not have a lot of time to spend in games. That is why we need to come up with something that is simple yet engaging. We also need to keep in mind that the levels do not last for a long period of time and can be finished within 10-15 minutes. BrickBash being a version of Breakout would first be well known to everyone so they do not have to spend the time to understand the game. This aligns with the value of the group which is committed to providing casual gamers with the simple yet engaging game.

## Architecture

### Technical Architecture

* Unity Engine

The game will be developed in Unity 5.2 Engine and be scripted in C#. Unity was chosen as it is a platform designed specifically to develop games, providing a specialized platform and toolset for game development. 

* C#

Similarly, C# was chosen as the scripting language as it commonly used language. All members of the team have previous experience in C#, a significant advantage over other languages

>Considerations

* SwinGame

All members of the team have the most experience with the SwinGame, having used it for the majority of previous coding projects. SwinGame, although easy to implement, would take a longer period of time to develop BrickBash with. This is opposed to Unity, which allows many animation properties and techniques to be developed using a designer, in a specialized Unity IDE. This is expected to save the team considerable team, allowing us to extend the original vision of BrickBash once functionally complete. SwinGame would require significantly more work to implement game animation and physics.

* Unreal Engine

The other consideration, Unreal Engine, was overlooked as no members of the team had any previous experience. Unreal is a professional grade game engine but would require significant training to implement with BrickBash

## Scope

1.     Brickbash will allow a maximum of 1 Player per game session
1.     Gamers will be able to interact with the gameplay ball with the gameplay pad
1.     The gameplay ball will reflect off the pad and break the gameplay bricks
1.     Brickbash players will get a maximum of 3 game play lives
1.     Brickbash players will be able to score points each time a brick is bashed
1.     Brickbash players will be able to continue playing immediately when a game session finishes
1.     Developers will be able to extend Brick bash’s source code from GitHub
1.     Brickbash will run on modern Windows PC’s
1.     Brickbash should have different gameplay levels
1.     Brickbash should have different gameplay difficulty settings
1.     Brickbash players should be able to turn off gameplay sound fx during a game session
1.     Brickbash players should be able to change backgrounds of the game
1.     Brickbash players should be able to use "power-ups" to enhance playing experience
1.     Player should be able to mute music during a game session
1.     Game should be able to record Top 10 high scores when completing a gameplay session
1.     Brickbash Players should be able to access menu options when starting the game

## Out of Scope
* Multiplayer option
* Co-op options
* Changing resolution
* Color Blind Mode

![](http://i.imgur.com/pFgIpmy.png)

## Cost Estimation & Funding Strategy

All man hours completed are on a volunteer basis. No funding will be provided for the duration of the project.
According to Casual Games Market Report 2007, expected price points for casual games in less than $20 dollars, local currency, to free (Casual Games Association, 2007). This pricing guideline will need to be considered in the release plan and been considered an assumption of the implementation of BrickBash.

##Release Plan

### Sprints

* Sprint 1 - 5 Business Days

> Day 1
* 5th May 2016

> Day 5
* 15th May 2016

> Completion Date
* 15th May 2016

* Sprint 2 - 8 Business Days

> Day 1
* 6th May 2016

> Day 5
* 25th May 2016

> Completion Date
* 25th May 2016


### Release

Projected release date will be Wednesday 25th of May, however, additional time for a final sprint may be allowed, depending on the instruction of the Agile coach. It is unknown the actual deadline for this project, but a shippable product must be implemented by the completion of Sprint 2.

## Risks

### Risk Management Plan

The risk is an inevitable part of any project. Hence, it is essential to analyze the potential risks, their impact on the project and the factors that can help control or mitigate these risks. This section outlines the most likely risks that may be encountered throughout this project. The next section explains what methodology was used to rate each risk.

### Risk Rating Methodology
Each of the risks has been given likelihood rating. The consequences of each risk have also been classified into different rankings. Finally, the likelihood and consequences rating are compared to provide a rating for the risk.

Fig 1.1 explains the likelihood criteria.

![Fig 1.1](http://i.imgur.com/5iGI9Ce.png)
*Fig 1.1*

The consequence legend is explained below in Fig 1.2

![Fig 1.2](http://i.imgur.com/7N0BVKg.jpg)
*Fig 1.2*

Based on how likely it is for an error to occur and how severe the impact could be, the severity of risk has been rated. Anything that is almost certain to occur will have high risk and the one that has a rare occurrence will have low risk. However, if a risk is less likely to occur but it has a catastrophic consequence, it would still be regarded as high risk. Similarly, if a risk has catastrophic consequence, it is regarded as a high risk and if it has an insignificant consequence, would have low risk. Fig 1.3 expands on how the risk would be rated depending on likelihood criteria and their consequence.

![Fig 1.3](http://i.imgur.com/cciBA2Y.png)
*Fig 1.3*

### Risk Identification

Risk Identification is the initial and the most important stage in the risk planning. For this project, an initial meeting was held to brainstorm through all the risks that may be encountered in the project. A number of issues were brought up in the meeting and were categorized. They are listed below:

* Operational Risk
* Technical Risk
* Miscellaneous Risk

The tables below lists these risks with a brief description and a risk rating. It also contains a risk mitigation description and the risk rating after the mitigation.

![Fig 1.4](http://i.imgur.com/IVJ8SLJ.png)
*Fig 1.4*

## Assumptions

The following assumptions for the development of BrickBash:  

* Users will have access to either a Window’s based PC or OSX machine
* Users have access to the internet
* Users are familiar with an app store or downloading software via the internet
* Users are familiar with a GUI game or have previously played a game  

In addition, according to the Casual Games Market Report, the following characteristics of video game users has been assumed:
(Casual Games Association, 2007)

## Target Customers

![](http://i.imgur.com/Pw7QQId.png)

The target players for the game are casual gamers aged 9-17 years old, however, players of the game are expected to be of all ages. The game will be short in duration which ensures that it doesn’t consume too much time, ideal for casual gamers. Furthermore, the simplicity of the game means the players from the lower age bracket can still enjoy the game without having to think a lot about the strategy. “Casual Gamers”

## Software development process

Agile methodologies will be used for the development of BrickBash. Scrum will be used due to its simplicity and familiarity  

With Scrum methodology, the “Product Owner” works closely with the team to identify and prioritize functionality in the form of a “Product Backlog”. The Product Backlog consists of features, bug fixes, non-functional requirements or whatever needs to be done in order to successfully deliver a working product. With priorities driven by the Product Owner, work is broken down into “Sprints” which typically last 30 days. BrickBash will be using 2 occurrences of 10-day sprints, based on the demonstration date of 25th May 2016.  

Once a Sprint’s Product Backlog is committed, no additional functionality can be added to the Sprint except by the team. Once a Sprint has been delivered, the Product Backlog is analyzed and reprioritized, if necessary, and the next set of functionality is selected for the next Sprint.

## Team Makeup

> Al Hutchings  

Al will be the product owner for BrickBash. Al has the least experience developing software from a technical perspective but the most experience leading a team.
Al will not be coding the game but will be closely involved in the development process overseeing how the product is shaping up. He will be providing the constructive feedback representing the broader customer’s point of view. He will have a key role in the decision making regarding any features if required.

> Krishna Adhikari  

Krishna Adhikari will be taking both the role of team leader and team member. He will be the team leader in programming aspect. He will be putting all the scripts together and setting up the scenes in Unity. He will be compiling all the resources and putting them together. The actual scripting will, however, be shared between Krishna and Zaid.

> Zaid Shakil  

Zaid is also sharing the role of team leader and team member with Krishna. He will be leading the team in the graphics aspect. He would be in charge of making the graphics or finding them if required. He will be managing all the other resources like graphics and sound. Krishna will, however, be assisting him if required.

## Communication

> Trello

Trello would be another important component of communication for the team. The fact that everyone has already used it makes it effective are implementable from Day 1. This will be the platform where everything will be recorded. After every meeting, when the tasks are divided, they will be put as cards, and assigned to the respective members with the due date. There will be sections for To DO, Doing Completed, Project Backlog, Iteration Backlogs and General items. This will be a visual representation of how the team is moving and how much of the assigned task have been achieved.

> Slack

Slack allows connectivity to Trello, facilitating group discussion and a centralised location for group activity notification. When cards are update on the group Trello board, notification is provided to the entire group


>Toggle

Toggl will be used to record the time spent by the team on the project. At the start of every task, it will be used. This would help us get an idea how much time is usually required for a specific task. This will help us estimate time for the project in the future. It also gives us an idea regarding who has contributed how much in the project. The graphs that can be generated can represent the data in a graphical way.