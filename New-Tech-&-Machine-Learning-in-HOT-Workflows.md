# Machine Learning in the HOT Pipeline
The goal of this session is to dream about how the HOT tie of the future work. And then to figure out our responsibility in delivering that dream. We will determine what role new machine learning tools should play in HOT’s work. We will get very specific about where such tools add the most value to the work of the HOT community. We’ll collaboratively design the workflow and tools that HOT Nation will use in the days to come.
For additional information see [blog post](https://developmentseed.org/blog/2017/09/15/power-mapping-with-machine-learning/) by discussion leader, Ian Schuler of Development Seed. 
## Advance Reading / Prompt
Start with First Principles
HOT's mission is to reduce the impact of disasters on the world's most vulnerable by creating a better data ecosystem for humanitarian response and disaster mitigation.
Important elements of this work include:
Creating open, up-to-date maps for humanitarian response and development
Mapping under-mapped areas
Building communities of mappers and geo-analysts within humanitarian response and vulnerable communities
Lowering the barriers to participation for those who are map users and map creators
This important work includes dual aspects of community building and building infrastructure for complex data. These tracks are not unconnected. For the data to be useful and for the community to be empowered, HOT must select tools that are approachable and useful to a range of non-technical responders, contributors, and community leaders. The choice of technology is the key. Anything overly complex or overly simple won't be used or will result in poor data.
## Machine Learning Today
For the most part, Machine Learning (ML) is pretty good at recognizing many of the things that humans can recognize, but not as good as humans.
Computers can work incredibly quickly at massive scale.
Computers can be remarkably consistent.
Computers can get good at seeing things that humans miss.


## Humans Today
Quite good at recognizing things.
Good at using context and good at determining what matters and what doesn't. Human’s understand and care about the world in ways that computers won’t.
Have a very good sense of how other humans likely want to use data.
Most of them are much more enjoyable to work and play with than computers.
Where to consider using Machines
Machines don't replace communities, but hopefully make their lives easier. Machines allow users to focus more energy on what really matters -> building a better map + building stronger, more resilient communities.
Looking for human errors and inconsistency
Focusing human attention where it matters most
Speeding human tracing by doing a first pass for human verification


## A strawman vision of a HOT workflow with ML elements

A HOT manager defines a new task and selects an area of interest. When creating the task she has the option of adding a number of context layers that use ML processing to provide mappers with more information about where to start mapping. Options might include: count buildings; identify damaged buildings; identify settlements; etc.

These context layers can be used to prioritize parts parts of the map or to help users select a square that fits their skills and available time. Mapping rural areas can involve monotonous time scanning through miles of forest looking for a settlement. ML preprocessing can help direct attention where it matters. 

A mapper selects a high priority grid square. In order to save time mapping, he selects a button that says "Suggest buildings". 

An ML process instantly provide suggested building outlines along with appropriate tags. The user QAs the data, removing false positives, cleaning geometries where needed, and fixing tags. When he is happy he saves the changes and pushes the changeset to OSM.

As mappers submit their changesets an ML process automatically scans the all looking for evidence of errors or vandalism. It provides a QA team using a tool like OSMCha with smarter flagging and ordering to spend QA time on areas of greatest need. As changesets are reviewed, the actions of the QA team help the process get smarter about what to flag and prioritize. In this way new "flavors" of mistakes may be more quickly noticed and addressed. 

Is this a good vision? What's a better one?
Where do we go from here?
What do we need from our:
community
leadership
geeks
infrastructure
partners/funders
to go from here?

# Session Notes

Recap: what is machine learning?

ML is using a computer to come up with an algorithm for solving a problem. You feed a computer lots of data and it works backwards to figure out what to do

HOT does lots of work with recognizing things in imagery – this is something that computers can be trained to do
We can use algorithms that have been trained on lots of data to speed up the image analysis process

Using computers to replace humans in doing mundane tasks (we can use computers for things that are boring for humans)
We want to be able to improve these algorithms and processes over time by adding more data

What is the right role of these machine learning processes and how can computers and humans work together?
We are no longer talking about extremes (we all believe that humans and computers should work together)
This information is too important not to have human input in the process

### Where are the opportunities for machine learning to be applied?
* Feature detection – buildings and roads (recall the FB presentation)
* Quantity surveying (ie. identifying the number of a certain object in a region)
* Livestock assessment
* Identify metadata/tags in unstructured text (eg. pulling locational information from harvested tweets)
* Identify clouds in imagery
* Change detection (can be used to help direct peoples’ attention to certain areas for further analysis)
* Use datasets beyond imagery (datasets that are too cumbersome/impossible for humans to effectively look through)
* Weather data
* Building materials
* Error and vandalism in OSM
* Adding efficiency to the HOT workflow

Note: what is the scope of this discussion?
Machine learning can be used for both data analysis and interpretation, and data creation
We should focus on data creation
ML applied to HOT workflow
ML can be used to provide contextual information to help guide mappers
What squares are more important for the user for focus on?
ML directs the mapper to tiles which are more likely to have buildings
ML can suggest outlines (eg. buildings) to the mapper
ML tells the mapper how difficult the tile will be to map – mappers can be directed to certain times based on their skills levels

Is HOT collecting metrics on what parts of the workflow are taking the longest?
This would be useful for us to know where ML would be the most effectively applied

Reactions to these ideas
Does this seem like a vision of the future that is worth pursuing? Consensus is yes
On the fence: each map has its own purpose – the context of each project matters for the type of data this is produced – local/remote partnerships are important

Interaction with locals
ML might best be applied to help remote mappers, but it is still important to empower local communities and engage with local knowledge

Can we identify the right problem to solve with ML?
ML efforts need to be directed – what is the roadmap that people developing these tools should follow
Lots of hearsay in the field – companies don’t know what others are doing
We need to know what has already been done, where more work can me done, and what is redundant to work on at this point

### Polling of the audience
Do you believe that we have enough information (about ML) about HOT’s needs to start doing this work?
Consensus: people don’t have opinions…
Should applications of ML be transparent?
Yes: adds improved user experience, literacy in how the system works, ethical considerations  
No: people won’t learn by experience, new users will be taught by the machine (this already happening anyways with other processes behind the scene)



