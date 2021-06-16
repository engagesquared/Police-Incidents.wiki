[[_TOC_]]

# Installation

# Background
The Police Incidents App is comprised of several components
1. **Channel Tab** - Allows users within a Team to connect and collaborate over incidents. Channel Tabs are where incidents are created.
2. **Personal App** - Allows a user to see the incidents they are assigned to, and the incidents they are managing. A user does not need to be a member of a Team to access an incident. If they aren't a member of the Team where the incident has been created, they won't be able to access the relevant Chat thread.

# Channel Tabs

## Incident Dashboard
The Incident Dashboard is the main page of the Incidents tab. It provides a high-level overview, showing active and closed incidents, incident summaries and descriptions, key events and who the incident manager is.

### Create a new incident 
1. Open the Incidents channel tab
2. Click the **Create Incident**. The New Incident Dialog will open.
3. Add the relevant Incident Title, Description, and Location.
4. In the Manager field, search for the user who will assume the Incident Manager role.
5. If you would like to add additional users, you can do so with the Team Members and Groups field.
a. Use the Team Members field if you would like to add users individually
b. Use the Groups field to add all users within a Teams Team (MS365 Group), or a Security Group.
6. Click the **Create Incident** button to finish creating your incident

### Opening a single incident
1. Open the Incidents channel tab
2. Click the **See full update log** button on an Incident to open the single Incident View

### Opening a chat thread
Each time an incident is created, a BOT will post a new thread to the General channel in the Team. You can use these threads to discuss an incident with your Team.

1. Open the Incidents channel tab
2. Click the **Go to chat thread** button to open the relevant discussion thread within the _General_ channel of the Team the incident was created within.

## Incident View
When you click the **See full update log** button an the Incident Dashboard, you are taken to the Incident View for a single incident. 

### Incident Team
Each Incident has users assigned to it, which make up the Incident Team. Use this feature to gain an understanding of which individuals are responsible for an incident, and what role/function they are assuming.

#### Managing the Incident Team
1. From the Incident View screen, click **Edit** on the Incident Team card. The Edit Incident Team dialog will open.
2. Update the team members by searching for a name in the text field. There can only be a single Incident Manager. Other roles support multiple users, but a user can only be assigned to a single role-type.
3. Click **Update Team** to finalise your changes.

_Note: this function only works on the Teams web or desktop client. Editing an Incident Team on mobile is not currently supported._

### Editing Incident Location
1. From the Incident View screen, click the **Edit** button on the Location card.
2. Update the location in the text field
3. Click the **Change location** button to publish your updates

_Tip: You can click the **See on map** button to open the location using Bing Maps

### Adding Incident Updates
1. From the Incident View screen, click the **+ Add** button on the Latest Updates card
2. Add a title and description to the update
3. Click the **Add** button to publish the update

### Adding Critical Decisions
1. From the Incident View screen, click the **+ Add** button on the Critical Decisions card
2. Add a title and description to the update
3. Click the **Add** button to publish the Critical Decision

### Collaborate with external users with Meetings
You can use Teams meeting to chat, share files, and video call external users. Creating a meeting for an incident is easy using the Incident Manager app
1. From the Incident View screen, click the **Schedule Meeting** button. A new meeting event screen will open. The new meeting will automatically add the Incident Title as the meeting name, and add the Incident Team as meeting attendees.
2. Add external users as meeting attendees (if required)
3. Send the meeting invite

Once the meeting invite has been sent, you can access the meeting chat and shared files. To open the chat
1. Open your Teams Calendar app
2. Right click the new meeting you just created
3. Click the **Chat with participants** option

### Assigning and managing tasks with Planner
Each time an incident is created, a new Planner task list is created.
* The Planner list name will be "Incident _[Incident Name]_" (e.g. Incident Missing Person in Perth)
* The Planner list will be created within the same Team the Incident was created from
* The Planner list will create default tasks and buckets from [a template Planner list](#Updating-The-Incident-Template).

#### Opening the Planner from the Incident View
1. From the Incident View screen, click the **Open Planner** button
2. A new web browser tab will open to the relevant planner list.

_Tip: You can also open the [Planner app](https://tasks.office.com/) in your web browser directly, and select the Planner list if you are assigned to the right Team._

#### Updating the Incident Template
As part of the app deployment, two items are created:
1. A Microsoft365 Group called **Incident Management Template**
2. A Planner list called **Incident {IncidentTitle}** assigned to that Group

When new incidents are created, the tasks and buckets in the newly generated Planner list are copied from the **Incident {IncidentTitle}** Planner template list.

Changing the tasks and buckets in this template list will update all newly-created Incident task lists.

### Closing Incidents
1. From the Incident View screen, click the **Close Incident** button
2. Provide brief closing remarks as necessary
3. Click the **Close Incident** button to finalise

Your remarks will be saved as an Incident update, and the Incident will be locked to avoid future changes and updates.

# Personal App
The Personal App offers another context for you to manage and access your incidents.

There are two tabs
1. **All my incidents** - Shows all incidents you are _assigned to_, regardless of role.
2. **Managed by me** - Shows incidents where you are assigned the role of Incident Manager.

## Reassigning incidents you are managing
If you are assigned as an Incident Manager to one or more incidents, you may need to reassign those incidents at times (for example, when you end a shift).
1. Open the Incidents Personal App
2. Click the **Managed by me** tab
3. Click the **Reassign My Incidents** button
4. There is a search field for each incident you are managing. Use the search field to find someone within your organisation to assign as the new Incident Manager.
5. Click the **Reassign** to reassign your incidents.

_Note: If you leave any field blank, those incidents will not be reassigned and you will remain the Incident Manager._