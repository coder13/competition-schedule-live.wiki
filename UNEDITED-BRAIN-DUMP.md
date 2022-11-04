# This is how I write notes to myself. I wanted to communicate as much information as I've written down

Welcome to the competition-schedule-live wiki!
So we issue JWT tokens to verify user's identity. We no longer need to maintain sessions. 
A user will import a competition. This is important as there will be other settings they must configure.
I will verify a user's ownership of a competition by hitting `{competitionId}/wcif`. This will be allowed if the user's access token is properly refreshed. I think I can refresh this in middleware when it expires.

When we import the competition, what needs to get copied?
The competition knows who it's organizers are....We can import that. This is trivially done with the `/competitions/{competitionId}` endpoint which already lists the user and delegates. We can update entries in a database that list which users have access to which competitions.

Table CompetitionAccess { userId, competitionId} 

I don't think it'll be horrible to fetch the wcif every time a user progresses a round. We can implement this first and then "cache" this data later if needed.
This endpoint could need to be hit 1-2 times per round advancement (15-30 minutes) per comp. This endpoint already gets hit way more with competitiongroups so I could actually be doing the WCA website a favor.

graphql mutation `progressRound(competitionId, roundActivity)` will advance people to the next round. We will need to keep track of which rounds have finished. We also want historical records. Entries from this table will never go away unless I specifically prune them.

Table ActivityHistory { competitionId, activityId, start_time, end_time }

This table keeps track of activities, when they started, and when they stopped.

I think I'm perfectly fine going with a sql database

We also need a table with competition_id and URL 
We may need to add some migrations to add extra columns to this. 

Table Webhooks { competition_id, URL } 

These are a set of servers/clients that users and delegates interact with that play together well. Delegates and Organizers import competitions and advance the schedules manually. The server receives the advancement events and communicates them in real time to the connected users. This does *not* have to all be 1 client or 1 server. Should heavily consider microservice architecture and multiple clients.
Flows I might desire:
- A client for delegates and organizers to track a comp
- The same website could also provide a login for users to view what's going on. This should be accessible by anyone authenticated or not.
- *if* a user is authenticated, they could "subscribe" to comp just by viewing it. If they are in the comp, they can "subscribe" to get push notification reminders of when the next event is.
- Allow organizers and delegates to "bring their own SMS" and create a way for users to subscribe to their group notifications.
- Delegates should also be able to configure web hooks to communicate with other services.

Servers I'll need
- Main authentication graphql server that also handles "importing" competitions, advancing them, and communicating to clients these events.
- Server to send out SMS texts to authenticated users. I'll need to figure out on this server how to get people to be able to subscribe. Probably text their registrantId to the number.

Delegate/Organizers
- "imports" competition
- configures webhook

They may need to bring their own messaging system. Can also be their own serverless function. 

The other purpose of this serverless function is to keep track of when a round is starting
rounds are strictly linked to stages 
Might add graphql?

graphql would need to listen requests and respond to them
everything would need to be auth
users could login and subscribe to events?
That would mean they would get a POST message from the webook everytime they're involved
This is an *event* driven system.

Where should we store this data?
We could store it *in* the wcif
this would mean any software would get access to it.
It also means we pollute the wcif with lots of extensions documenting start time.
This also means, since we're manipulating the wcif, that we could possibly invalidate certain changes.
Would also put lots of strain on the WCA server.

If we stored these entries in an external DB, then we can choose when we "import" and "export" as well as not put strain on the WCA server.
Cost: $15/mo

What exactly would the serverless function do?
Graphql server,
interacts with db
authenticates users
for users who can edit a competition, process the rounds advancing
we can have users configured as stage managers and pick which stage they manage
For a given stage, users can "advance stage" to the next round activity
when this event occurs, a new row gets inserted into the DB describing the exact time of this event. It's likely worth storing the activity id, stage name, activity code, timestamp, and user who advanced.
Users should be able to (in some way) sign up 