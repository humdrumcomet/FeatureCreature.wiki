# Design
Feature Creature is a project management tool designed to take feature creep and turn it from a problem to an asset. 

## Features (Creeping)

1. Feature Creature should have a visualization of the entire project from start to end with the ability to view sub portions of the project. The object with this is to be able to at once see progress towards the ultimate end goal, while still keeping track of daily level work to do and accomplishments. It also provides a sort of direction mind map to allow the user to put down paths of investigation that can either become critical, or atrophy and become vestigial

  a. Each node under the project will have children and siblings which will enable visualization of a "feature's" importance. As it has more connections, the more important it becomes thus enabling the user to visualize when a feature isn't critical and should be left to a later time

  b. Each node should be able to have its own sub items, allowing for a node to contain more specific tasks that relate to its progress towards completion

2. Feature Creature should have individual task level time tracking to enable the user to see where they are spending their time and adjust appropriately

3. Feature Creature should be able to transform between many different forms of project visualization, including GANTT, PERT, and KANBAN to take advantage of each of their strengths. Kanban providing daily (or larger) task viewing and checkout; gantt, for long term planning; and pert, for identification of critical paths etc.

4. Along with the visualization, the user should be able to log tasks with notes associated with nodes or tasks that allow for tracking of the thought process and evolution of ideas. This can make it that ideas that initially seem incomplete but where headed in the right direction can have time to percolate and be reincorporated into a later state.

5. Feature creature should be set up in such a way that the project can be either distributed, or centralized (if using sql, set up to use either sqlite or postgresql, whichever the user prefers). It should thus also allow for permission levels and administrative control of the project files if using a centralized model. The reason for this is to allow for individual or small projects to be set up and started with little to no overhead, but as things evolve/progress, it can grow to meet the needs or larger teams.

6. Feature creature should be display agnostic. That is to say, all calculations (like computing the nodes' relationships, edges etc. should be done in such a way that it is possible to swap out different display methods.

## Interaction with the tool
One of the questions we need to answer is how is a user going to interact with the tool. Is it purely a command line tool with a visualization which cannot be modified? Or are we going to allow the user to modify things in the visualization tool for example by adding a new node. Or do we have both?



### Things to consider
1. Ease of use
2. Having consistency across the visualization and cmdline application

## Specific Implementation Methodology
The toolboxes thought to enable the above are D3.js, for the visualization; python, for the backend; and postgresql and/or sqlite (or maybe dqlite by canonical for distributed sqlite), as the storage unit for the data.

### Potential tools
1. [Electron](https://www.electronjs.org/docs) -  This is in pure javascript but has the benefit of working natively with HTML, CSS quite easily. It is also a tried and tested tool.
2. [Flexxui](https://github.com/flexxui/flexx) - Pure python. Not sure on the robustness of the tool.


### Rules:
    - Ideas are nodes in Lightening 
    - Child ideas are dependant on tasks within parent idea
    - Groups are containers for ideas and can be arbitraily nested and contain as many ideas
        as needed. A non-expanded group will show all connections to other groups
    - Tasks exist within ideas and start and terminate at ideas
    - Tasks can have subtask and be introduced aribtrarily
    - Tasks never exist in parallel with ideas at the top level but sub ideas can exist parallel to 
        tasks
    - Each view (pert, kanban, gantt, lightening) can display entire chart or single idea with
        sub-ideas, or tasks with sub-tasks depending on chart

### Objects:
    - Group
        - Notes
        - Parents/children (inherited)
        - sub/super (inherited)
        - Status (inherited)
        - Description (inherited)
        - Tasks (inherited)
        - Progress (inherited)
        - Creator (inherited)

    - Ideas
        - Notes
        - Parents/children
        - Genesis Date
        - Status
        - Description
        - Tasks
        - Progress
        - Creator

    - Tasks (actionable items)
        - Create date
        - Start date (theorectically assigned by parents)
        - Due date
        - Time spent
            - Sessions
        - Parents/children
        - Status
        - Description
        - Progress (if a parent)
        - Creator
        - Asset required
        - Team (assigned to)
        - Urgency
        - Recurrence
            - Rate
        - Time info
            - Optimitic Completion
            - Probable Completion
            - Pessimistic Completion
            - Slack

### Views:
    - Lightning
    - Gantt
    - Kanban
    - Pert
    - Burndown
