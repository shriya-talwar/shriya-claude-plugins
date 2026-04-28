Objective:
I want to organise a game day for my team 'Dispatcher'. We want to mock a few incidents / monitors in staging or inject them as a part of this game day for engineers to work on so that they're ready for their oncall when it arrives. 

Total duration for game day would be 3 hours, so consider this while preparing the plan. 

Inputs:
- Old post mortem documents on the incidents that have already occured in the team 
- Slack channel for alerts that have occured in the past few months
- Dispatcher repo to tweak what went wrong / how to tweak the monitors / create those mock scenairos in staging.
- Wiki for past game days

Use the following instructions:
1. Past post mortems
    - Lookup jira for all the incident related tasks: https://deliveroo.atlassian.net/browse/LOG-7134 
    - In each of these parent task, there would be a task for post mortem that has post mortem document link added to it. Capture those. If there is no post morne doc link in the task, use the incident id (im-4703) and get its document from google: https://docs.google.com/document/u/0/?tgif=d&q=im-4062
2. Past game days:
    - https://docs.google.com/presentation/d/1KFbEiRsYh6U65tMaCpCqAGjjXpIOeg5WrUQdDfe5xMY/edit?slide=id.g307250fb7cc_0_303#slide=id.g307250fb7cc_0_303 
    - https://deliveroo.atlassian.net/wiki/spaces/DEL/pages/4381639064/Game+Day+Ideas 
    - https://deliveroo.atlassian.net/wiki/spaces/DEL/pages/4371612883/Game+Day+01+12+2023
3. Deliveroo - dispatcher game day guide and references: https://deliveroo.atlassian.net/wiki/spaces/DEL/pages/4373282910/Dispatcher+Game+Day
4. Dispatcher repo: https://github.com/deliveroo/dispatcher/, https://github.com/deliveroo/dispatcher-dynamodb-stream-handler/
5. Slack channel: https://doordash.enterprise.slack.com/archives/C5BAK2Q2U 
6. Use the above resources, to get top pages (monitors) + incidents that we use in our game day. Create a plan on how to inject or recreate those issues so that the monitor gets fired or incident situation occurs. 


Expected output:

Create the following files: 
PM.md - List of all the PMs extracted along with summary (1 para only)
Alerts.md - List of all the top alerts worth replaying / investigating
Plan.md - List down all execution steps, setup needed for host as well as the team, total time distribution and objectives.
Ideas.md - List down ateast 10 game day ideas - both small and big issues 
Gameday-plan.md - Step by step instructions to create 5 of issues, expected output, along with references to past incident / monitors
Intructions.md - Step by step instructions for engineers to follow during an incident (how to create incident / how to page) 



-- any time of day we can get paged - set of instructions for next incident / ping people
-- rider incentives gets dispatcher one 
-- ask shubham to be EM 
-- create an incident, fix / rollback the issues, have a summary, page next person
-- actions:
    - who all are participating 
    - EM handling - check with shubham 
    - incidents to inject 
    - prep for incident
    - call at retro call
-- areas to inject:
    - scaling related
    - hopper / missing env variable
    - kafka
    - code change 
    - dynamodb 
    - feature flag