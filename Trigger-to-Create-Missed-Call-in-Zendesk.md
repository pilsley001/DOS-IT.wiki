A Ticket within Zendesk will now get created automatically when a call is Missed/Not Answered through Planet Numbers.

The trigger ``Assign Abandon Call`` will fire when a call is logged into Zendesk as a New Ticket and will record the following details:
  * Status is ``New``
  * The Subject string is ``Missed call``
  * Group ``Abandon Call``
  * Two tags called ``callback`` and ``missed_call``
Changes the Brand from DOSLTD to Worktop Express

When Ticket has been created it will then email the **``Phone Alerts``** Group within Team Zeus using the following email which has been setup in the Settings Menu --> Extensions and is called ``Missed Call``

[group-cj6nkn@postmark.teamzeusapp.com](group-cj6nkn@postmark.teamzeusapp.com)

This will alert the Group that a missed call has been logged on Zendesk which will fire a trigger ``Missed Call``

 * Status is ``New``
 * Subject text contains ``Missed call``
 * Group is ``Abandon Calls``

This can then be viewed within the View section called Abandon Calls, where a new group has been setup based on Customer Support personal. The Ticket will appear if the following is meet
 * Status is Less than ``Pending`` (i.e. it is either New or Open)
 * Group is called ``Abandon Calls``
 * Tag contains ``missed_call``
