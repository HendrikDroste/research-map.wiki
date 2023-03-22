Organisational structure of the team:
At the beginning of the project, the team was divided into "architecture" teams based on the previous knowledge and wishes of the individual members. The team was thus structured as follows:
teams	frontend	backend
	architecture	charts	deployment	database	webscraping	datascience
feature x
(for example Keyword Network)
	team for architecture of frontend	team for charts in the frontend	team for deplayment	team for database	team for webscraping	team for datascience
feature y
(for example
Dashboard)

						
feature z
(for example Seach)
						

As can already be seen, the individual teams were still divided into sub-teams. However, these sub-teams should rather be seen as areas of responsibility within the teams. This means that, for example, one person within the backend team was primarily responsible for web scraping, but also dealt with other backend issues. 
In addition to the team division, the team appointed a permanent project manager at the beginning of the project. This person was mainly responsible for the coordination between the teams and the long-term time planning.
During the project work, the team's organisational structure changed. The reasons for the change are discussed in detail in chapter 6. After the organisation changed, the members were no longer strictly divided into "Architecture" teams but were part of "Architecture" and "Feature" teams. This can be visualised in the following diagram:
teams	frontend	backend
	architecture	charts	deployment	database	webscraping	datascience
feature x
(for example Keyword Network)
	team for architecture of frontend	team for charts in the frontend	team for deplayment	team for database	team for webscraping	team for datascience
feature y
(for example
Dashboard)

						
feature z
(for example Seach)
						

teams	frontend	backend
	architecture	charts	deployment	database	webscraping	datascience
feature x
(for example Keyword Network)
	
team for feature x

feature y
(for example
Dashboard)

	
team for feature y

feature z
(for example Search)
	
team for feature z


As can be seen, during the project a team organisation emerged in which teams existed in different forms of the two dimensions "Architecture" and "Feature", so that most members were located in different teams at the same time. The diagram also shows that the members within the "Architecture" teams were responsible for different features and the members within the "Feature" teams were responsible for implementing the feature for their part of the architecture. An example of this team organisation is that there was a "feature" team that took care of the implementation of the "Topic Network" chart. The members of this "feature" team came from the "architecture" teams for the frontend and the backend respectively.
The relationship between the lecturers and the students during the project work shows certain parallels to the roles of the project management framework Scrum. The lecturers have certain similarities to the role of the "Product Owner" and the students have similarities to the role of the "Development Team". The similarities of the lecturers to the role of the product owner are that the lecturers represent the interests of the university as a stakeholder and have set a guiding framework for the developed software so that the result of the project also meets the expectations and requirements of the university. The similarities between the students and the role of the "Development Team" are that we implemented the tasks independently and on our own responsibility. The significant difference between the work of this project seminar and the roles of Scrum is the degree of freedom we had as students in the implementation. While the "product owners" in Scrum firmly specify which features are to be implemented, the lecturers in this project seminar only provided a guiding framework, so that we students could decide independently not only how to implement the features, but also what features to implement.
Process organisation of software development:
The software development process can essentially be described as "agile". This is because the scope of the project was defined in advance only at a high level of abstraction and therefore adapted dynamically at a lower level of abstraction during the project. In addition, the phases of software development were not strictly separated from each other but went hand in hand in parallel. 
The fact that software development was essentially "agile" can also be seen in the weekly jour fixes. Here, too, certain parallels to Scrum can be seen, as the Jour Fixe meetings have similarities to the Sprint Meetings in Scrum. The similarities are that during the Jour Fixes, as in Sprint Meetings, the work done by the development team was discussed and suggestions for further features were made by the lecturers. In contrast to the sprint meetings, the features presented and discussed in the jour fixes were not always finished. Another difference is that the frequency of the Jour Fixes was higher and the duration shorter than in Sprint Meetings in Scrum.
In the spirit of agile development, the team worked with Kanban boards. Here, tasks were always documented after the Jour Fixes. In addition, at least one responsible person and a deadline were recorded for each task. The Microsoft Teams software was used for communication. In addition, other practices such as "pair programming" were used in places during the development.
The timeline of the project was to create a running first version of the software by the December holidays and a full running version of the software by the final presentation. The completion of the first running version was delayed until early January, the second version was ready on time before the final presentation. 
The following sketch illustrates how intensively the individual software development activities were carried out over the course of the project:
 
As can be seen, the activities to define the software (red) have steadily decreased. At the beginning, the team spent a lot of time thinking about what the interactive research map could look like. The further the project progressed, the more the definition of the software was about detailed decisions rather than the overall product. The software design activities (blue) were also intensive at the beginning of the project and have diminished over time. However, during the project, design decisions were discussed even at the advanced stage of the software. The implementation activities (green) started slowly at the beginning of the project and only became more time-consuming when the definition and architecture of the software had been clarified at a high level of abstraction. From this point on, implementation activities were constantly high. The testing activities (orange) were always carried out constantly as soon as the implementation activities had started. This is because the software has always undergone full testing when new features have been implemented. Before the completion of the two current versions (see above), the testing activities were intensified and the software was deliberately tested for edge cases in the full test.
As a qualification to the above graph, it must be said that the individual lines only estimate the approximate effort of the development activities, but do not quantify them exactly.
