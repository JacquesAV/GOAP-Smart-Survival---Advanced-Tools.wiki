# Evaluation Proposal
Utility-Based Agents and their weights will be tested in Unity for their ability to compete with one another, measuring the performance of certain weights and what becomes most encouraged in a survival scenario. In this evaluation, the same system will be used with different workloads, and goal oriented action planning, or GOAP, will be used for the AI.

# Justification
As elegantly put by MIT alumni Jeff Orkin, “A goal-directed character displays some measure of intelligence by autonomously deciding to activate the behavior that will satisfy the most relevant goal at any instance” (Orkin). This is the fundamental nature of GOAP agents, being able to dynamically and effectively plan out a series of decoupled actions based on its perceived environment and personal beliefs with the intent of achieving a given goal. This could potentially function well with a gene selection simulation, as agent genetics will adapt towards values that make their goals easier to achieve.

Despite not being widely used, GOAP has shown to be a highly valuable form of AI, having been used in big game titles such as F.E.A.R 1 & 2. According to Matthew Rice, a senior software engineer in the development of these games AI, implementing GOAP did “not necessarily mean that the AI is any more difficult to kill, it just means that the environment is richer, and the player is more engaged in the combat” as it feels a bit more realistic (Nutt). As such, as this form of AI becomes more widely used and efficient, it will become increasingly more relevant to test in new interesting ways.
Although simpler forms of AI could have been tested with genetic selection, what makes GOAP special is its already heightened placement of importance on accomplishing a set list of tasks, and is highly expandable to existing systems, which makes it seem particularly fitting for a simulation intended to find the best combination of genes. For example, a finite state machine needs to predefine transitions between states and actions, requiring major changes to expand further, while in a GOAP system, you would define the new state or action and instead declare a list of preconditions and effects that would then make it valid or not. Despite the GOAP agents in this simulation having access to a limited number of actions, this system will make it easy to expand for future improvements and implementations.

# Algorithm & Big O analysis
When considering the big O notation for the simulations genetic mutation method, it only comes out to be O(1), as only a random offset value is being applied to each new generation of agents, scaling proportionally to the number of agents being created.

The way GOAP agents construct their action plans is using the A* algorithm. The agent will iterate over its goals and check if there is a valid line of actions that would allow it to be achieved. This is done using a planner class, which “just needs to implement its own classes for A*’s node, map, and goal” (Orkin) to function. This algorithm is what ultimately causes this implementation to have a O(b * 2^d) notation, where b is the number of goals and d is the number of possible actions. This is due to the node structure, where every single possible combination of actions has to be tested and explored for every single goal that the agent has before returning possible valid action plans that can be chosen from. This means that the simulation can become unsustainable at large implementations, having both major performance and memory drawbacks.

# GOAP Implementation
The current GOAP implementation used in this simulation is a greatly improved version of a much older and less advanced implementation of mine. Originally inspired by a resource collection simulation by Brent Owens, and then adapted from an official unity tutorial titled ‘Goal Driven Behaviour’ (de Byl), a simple GOAP simulation was created in which patients visit a hospital in order to be cured by doctors. This hospital simulation was then adapted and improved into a treasure hunter simulation, where the agent would collect treasure and remain well rested.

![image](https://user-images.githubusercontent.com/65514075/177883289-791ec95f-be8f-438e-b1f1-0a5fb92b14b0.png)

_Figure 1. Original GOAP hospital simulation_

![image](https://user-images.githubusercontent.com/65514075/177883372-4d0320bf-3589-42a1-a2a2-f3cfe8ebfc46.png)

Figure 2. GOAP treasure hunter simulation


# Simulation Scenario
The map, which will use the same settings for each generation cycle, will be populated with three separated tribes of cavemen who must go out, forage for food, and return home before nightfall. At the end of the day, cavemen have a chance to share food as well as to die. Then the simulation is unbiasedly repopulated with the survivors for the next generation cycle. One tribe will begin overly generous, another neither generous or greedy, and one that is overly greedy. Agents have three different genes that will mutate as the simulation progresses;
Generosity
* The likelihood of an agent sharing excess food to another starving agent.
* Hardiness over Speed
* * Hardiness grants an inherent boost to an agent's survival chance.
* * Speed grants an inherent boost to an agent's final movement speed.
* * These two genes directly conflict with one another, increasing or decreasing inversely proportionately to each other.

![image](https://user-images.githubusercontent.com/65514075/177883746-950ab832-297e-47c2-ab22-e83beec25937.png)

Figure 3. Relationship between hardiness and speed

Each simulation ran a total of 100 generations, each being repopulated with 50 agents. The map would be populated with 75% of agents in food. All agents, regardless of tribe, begin with an even split for their hardiness over speed gene, and are treated unbiasedly when being placed or saved for future generations.

# Simulation Expectations
What this simulation expects to find is whether AI such as GOAP agents are capable of effectively reaching a genetic equilibrium point. As such, either all tribes should approach similar genetics, or drastically different levels of generosity should lead to genetic specializations.

![image](https://user-images.githubusercontent.com/65514075/177883853-15be0d16-052d-430a-b97e-abae8de459ee.png)

Figure 4. Preview of simulation environment in action

# Comparing Generosity over Generations

![image](https://user-images.githubusercontent.com/65514075/177884324-7b1acc55-a6ef-4e24-a0a2-39ee75a69783.png)

The general trend for the neutral survivors was an overall increase in generosity, having reached an average end point of approximately 0.71 out of 1.

![image](https://user-images.githubusercontent.com/65514075/177884441-be6caf1f-1ccf-45f0-b6e0-b858c58de0da.png)

The general trend for the greedy survivors was a drastic increase in generosity, having reached an average end point of approximately 0.65 out of 1.

![image](https://user-images.githubusercontent.com/65514075/177884454-71fd7c80-55bc-4e8d-8d82-5885043e1fe6.png)

The general trend for the generous survivors was an overall decrease in generosity, having reached an average end point of approximately 0.74 out of 1.

Based on the generosity data belonging to the surviving agents, this data suggests that a generosity rate of approximately 70% is ideal. This matches the simulation expectations of having all tribes tend towards a common value. This is likely due to the potential benefits of having additional guaranteed children in the next generation at the cost of a single unit of food being greatly preferred. Despite this trend, only rarely did an agent have the opportunity to share a piece of food, as few would be able to collect more than a single piece of food. This means that if more agents were able to collect greater amounts of food, while still having a substantial number of starving agents, there would be more competition for the reserved repopulation ratio, which could have had a different impact on the change in generosity for the tribes.

# Comparing Hardiness over Speed over Generations

![image](https://user-images.githubusercontent.com/65514075/177884566-b83d0bb2-4f2c-4f69-a5e4-9fd6887939a0.png)

The general trend for the neutral survivors was an overall decrease in hardiness, having reached an average end point of approximately 0.39 out of 1.

![image](https://user-images.githubusercontent.com/65514075/177884622-8d08b49f-24df-4edc-a56d-874d42dcc144.png)

The general trend for the greedy survivors was an overall decrease in hardiness, having reached an average end point of approximately 0.14 out of 1.

![image](https://user-images.githubusercontent.com/65514075/177884642-ab393c17-40b1-42f2-8d15-fd05dec6ceaa.png)

The general trend for the generous survivors was an overall decrease in hardiness, having reached an average end point of approximately 0.23 out of 1.

Based on the hardiness over speed data belonging to the surviving agents, the average between all tribes is approximately 0.25 out of 1 for hardiness. Despite this average, the neutral tribe is not valued as closely to the greedy and generous tribes results, but the data still clearly suggests that prioritizing speed over hardiness was more beneficial, somewhat confirming the simulation expectations. This is likely due to faster agents guaranteeing at least a single unity of food, as being completely hardy would only be able to negate the hunger penalty at best, but would likely leave the agent unable to compete for food collection against faster agents. This means that if more food was available and nearby, hardiness could become more inherently useful to agents, as currently it is more important to reach the very limited food supply faster. In addition to this, faster agents are also more likely to reach home before the end of the simulation day, preventing a heavy penalty from being applied. This also means that if the simulation day would run for longer, slower agents would be less likely to be negatively impacted by not having reached home in time.

# Comparing Survival Chance over Generations

![image](https://user-images.githubusercontent.com/65514075/177884732-1ff73863-4743-4ad9-8ecb-00195267607f.png)

The general trend for the neutral survivors was a consistent survival rate, having reached an average end point of approximately 71%.

![image](https://user-images.githubusercontent.com/65514075/177884742-682530c2-c81b-427f-9b9e-2c836cfb6d49.png)

The general trend for the greedy survivors was a consistent survival rate, having reached an average end point of approximately 60%.

![image](https://user-images.githubusercontent.com/65514075/177884754-15837349-a377-4cff-b561-23ce96a6395a.png)

The general trend for the generous survivors was a consistent survival rate, having reached an average end point of approximately 74%.

Based on the data, the average survival rate of all simulations was 68%. Across all simulations, the overwhelming majority of surviving agents were those that had acquired at least one unit of food, whilst outlier agents below this percentage were either starving, homeless or both. Due to the simulation environment, there was little that influenced any actual trend or change over time. A larger demonstration of change could be displayed if the simulation environment is modified to allow for a greater range of success and failure, such as increasing the duration of the simulation day, the size of the map, and the amount of food.

# Conclusion
Overall, the simulation has demonstrated an effective combination of the versatile GOAP agent and gene mutation, allowing for an interesting way of testing the technology and how it can be used for dynamic simulations. 

Surviving agents across all tribes tended towards a generosity likelihood of 70%, and would greatly favor speed by 75%, which matched simulation expectations as regardless of starting points, tribes would slowly trend towards an ideal for the current simulation environment conditions. 
Despite clear trends for genetics having been demonstrated across the simulation, the survival chance of surviving agents remained relatively consistent. This is likely due to the lack of possible degrees of success and failures, which could be mitigated by increasing the size and complexity of the simulation.

Most of the simulation can be improved by running a greater number of generations and agents, reducing the maximum genetic mutation range, by increasing the simulation environment size, and by implementing new actions and environmental factors that can affect survival.

# Simulation Limitations
Although the simulation was a success, there were major limitations that kept it from being as effective as it could have been. These include the method in which agents are saved and the number of agents that are processed.

The main limitation was with the method in which Agents are saved, which prevented the simulation from being able to run a large number of generations. In the current implementation, the UnityEngine class AssetDatabase was used for managing the saving of agents at the end of a generation cycle. Although this functions and runs smoothly for the first couple of generations, it begins to slow down with each new generation. This is due to how AssetDatabase functions, where every time it refreshes, it will scan through all assets and packages for changes since the last scan (Unity). This process takes longer each time the more agents get saved, eventually taking up to several minutes to save a single generation. One potential solution for this is to have only a single agent be selected and saved each generation, which would substantially increase the number of generations that could be run before the AssetDatabase is unable to keep up. Another solution would be to disable the automatic refreshing functionality and to instead have this be done at the end of the entire simulation, but then this does pose some risk of crashing if it is unable to process every new change.

# Future Simulation Extensions
As previously discussed, GOAP agents are easy to expand upon due to how decoupled their actions are from one another. This means future simulations can be made of much larger scales with additional survival parameters and requirements. For example, it could be extended to requiring agents to have to rest during a simulation day, creating an opportunity to even mutate how much and when they will value certain actions and goals. This specific example could be done by having a tiredness level proportionately affect an agent's food collection speed, meaning that the point at which an agent must rest can mutate, testing when an agent prefers to rest than potentially wasting too much time on a long harvest. However, despite the ease at which it can be expanded, it is important to refrain from either having too many agents or new available actions at once, due to its exponential memory and performance usage.

# Works Cited
de Byl, Penny. “Goal Driven Behaviour.” Unity Learn, 2 February 2022, https://learn.unity.com/project/goal-driven-behaviour. Accessed 6 July 2022.
Nutt, Christian. “The Technology of F.E.A.R. 2: An Interview on Engine and AI Developmen.” Game Developer, 19 December 2008, https://www.gamedeveloper.com/design/the-technology-of-f-e-a-r-2-an-interview-on-engine-and-ai-development. Accessed 6 July 2022.

Orkin, Jeff. “Applying Goal-Oriented Action Planning to Games Defining Terms.” MIT Alumni Media, 203, http://alumni.media.mit.edu/~jorkin/GOAP_draft_AIWisdom2_2003.pdf. Accessed 6 July 2022.

Owens, Brent. “Goal Oriented Action Planning for a Smarter AI.” Game Development, 23 April 2014, https://gamedevelopment.tutsplus.com/tutorials/goal-oriented-action-planning-for-a-smarter-ai--cms-20793. Accessed 6 July 2022.

Unity. “Manual: Refreshing the Asset Database.” Unity - Manual, 2021, https://docs.unity3d.com/Manual/AssetDatabaseRefreshing.html. Accessed 6 July 2022.

# Additional Resource Files
[GOAP Simulation Report.pdf](https://github.com/JacquesAV/GOAP-Smart-Survival---Advanced-Tools/files/9067765/GOAP.Simulation.Report.pdf)

[Tribes Raw & Processed Data.xlsx](https://github.com/JacquesAV/GOAP-Smart-Survival---Advanced-Tools/files/9067768/Tribes.Raw.Processed.Data.xlsx)

