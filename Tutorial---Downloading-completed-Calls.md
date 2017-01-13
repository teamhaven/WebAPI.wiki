The first thing to understand is that TeamHaven does not offer a way to bulk download all of the data from all of the completed Calls in a Project. Instead, the data must be downloaded one Call at a time. While initially this might seem an onerous restriction, when used in the proper overall solution, this works perfectly well.

The trick is to know _when_ a Call has been completed so that you can download it, and this is where we meet our first piece of the TeamHaven Web API - Integration Events.

In a nutshell, Integration Events are TeamHaven's way of informing you when something interesting has happened. There are several different event types, but for this scenario we only need to focus on the "Answers updated" event, which is raised when a Call is completed for the first time and it's answers are uploaded to the TeamHaven server, or when somebody updates the answers at a later date.

