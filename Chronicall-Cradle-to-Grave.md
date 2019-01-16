# Cradle to Grave

***
This routine should assist in helping you to understand how Chronical handles calls
***
# Introduction

Chronicall logs detailed information about every call that enters or leaves the phone network. Cradle to Grave is an intuitive and simple way to view this information. It shows you exactly what happened to any call on your system from beginning to end.

Cradle to Grave reporting means that you can expand each and every call to view its ringing, talking, queue, hold, and transfer events, as well as each agent, hunt group, and external party involved at each step along the way. You can sort, search, filter, and rearrange the tabular data or export it directly to a spreadsheet program for further analysis  
***
To start, select Cradle to Grave under the `Reports` category on the Chronicall main page.  
***
# Select Time Frame
The first step will be to select time frame options  

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/time_frame.PNG)  

Here you can select any day, week, or month within the timeframe  
By accessing the `Advanced` option, you can add more flexibility to your timeframe options; i.e., specific times of day, shifts, days, etc.  

To narrow search then you can use the [Cradle to Grave Filters](https://github.com/pilsley001/DOS-IT/wiki/Chronicall-Cradle-to-Grave/_edit#cradle-to-grave-filters) when complete then press the `Execute` button to display a chronological list of all calls within the time frame entered  
If the error message below appears then you need to select a Time Frame by clicking on a valid Date, Month or Year.  
 
![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/tmefrm_error.PNG)
***
# Cradle to Grave Filters

There are 3 levels of filters they are as follows 
 

[General Criteria](https://github.com/pilsley001/DOS-IT/wiki/Chronicall-Cradle-to-Grave/_edit#general-criteria)  
[Event Level](https://github.com/pilsley001/DOS-IT/wiki/Chronicall-Cradle-to-Grave/_edit#general-criteria)  
[Call Level](https://github.com/pilsley001/DOS-IT/wiki/Chronicall-Cradle-to-Grave/_edit#call-level)
***
# **General Criteria**

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/General_Criteria.PNG)  

Use this to search for general agents/groups, or to filter information by calls and/or chats.
***
# **Event Level**

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/Event.PNG)  

These filters consist of basic or common filters. Search for calls involving specific agents, groups, and calls that contain specific events (ringing, queue, talking, hold, transfer, etc.)
***
# **Call Level**

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/Call_level.PNG)  

These filters are more advanced because they allow you to drill down to find calls that fit very specific criteria. You can search for call directions/duration, event duration, calls that involve a specific number, etc. 
***

# Xmia Report Layout

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/ximareport.PNG)  

The standard layout shows the following columns  

Column Name|Comment|
|---|---|
|Call Info|Shows Id and type (Internal, Inbound or Outbound)|  
|Duration|Duration of call|
|Calling Party|Number who called|
|Receiving Party|Name of Agent or Group|
|Caller|Shows who called Internal only|
|Location|Location of call|
|Group|Name of Group|
|Start Timestamp|Date and Time|
|End Timestamp|Sate and Time|
***

Against each call there is a `+` sign, by clicking on this  it will give you the ability to see the finite details of every call from beginning to end, including every `life event` of the call. Listed below is an explanation of each event that you might see in a breakdown of a call in Cradle to Grave.  

![](https://github.com/Team-Zeus/dosIT/blob/master/wikiimages/CallDetails.PNG)
***
# Meaning of Terminology of which you might see on an Inbound or Outbound Call

**Auto Attendant** - Typically the initial event is when an inbound call is presented, an event where the caller is listening to and interacting with the initial message. For example, an initial message could play telling the caller ` press 1 for Sales. or press 2 for Support`  

**Queue** - When an inbound call comes into a hunt group and no agents are available to answer the call, the call will enter a queue for that hunt group, if enabled. The event represents the caller waiting to be answered by an available agent.  

**Overflow** - When a call comes into a hunt group and no agents are available, and if configured will redirect the call to a different hunt group.  

**Ringing** - An event where the agent's phone is ringing.  

**Talking** - An event where the agent is talking to an external party or another agent.  

**Hold** - An event where the caller is placed in a hold state. The agent that placed the caller on hold is the only agent that will be able to take the caller off hold.  

**Park** - A park event is similar to a hold event, except callers on park can be picked up by other agents.

**Calling Drop** - Calling drop signifies that the caller was the first to hang up on the call.  

**Receiving Drop** - Receiving drop signifies that the receiver of the call was the first to hang up.  

**Voicemail** - An event where the caller is in the voicemail box. Most of this time will be spent leaving a message, but any other action that can be taken within the voicemail box will also be counted here.
***



