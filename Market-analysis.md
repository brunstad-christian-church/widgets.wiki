## What are widgets?
Small components with specialized functionality. The ones in use today are
- Calendar: Show events from selected calendars.
	- Week
	- Month
	- Ical: On the portal, the user can choose what calendars to subscribe to. Each user as a personal ical link that they can use to add the portal calendar to their phone. Here they will see the events of the calendars subscribe to.
- Birthday: Show names of those who have a birthday today or within a few days. The most common use case is for a local church to have this on their site and only show birthdays of the members of that church.
- News feeds: An aggregated view of news from local churches and other selected sources like HAM. This widget is only in use on the portal front page.
- TV guide: It's supposed to show the time and title of the broadcast on BTV the next 24 hours or so, but recently, BTV has changed the way they publish this data, so this widget is not functional at the moment. If functional, the widget will be used on the portal, and may also be used on local sites if they wish.
- Search: Person search on portal. This let's the user search for contact info of other members. Each member can choose whether they are searchable. If they choose to be searchable, the can let all BCC members find them, or only those from their local church. Member A can only find member B if B can find A. We may want to change this in the future. 
	- Search on local sites: some sites (e.g. Oslo/Follo) have a search bar that let's you enter a search string and hit enter. It will then display results in two categories: Articles (news articles from the local site containing the search bar) and Address search (contact info of members matching the search string).
- Top bar: A header if you will. It contains...
	- a home button which will take the user to portal.bcc.no.
	- a search box. The user can search BMM, Literature or contact info of other members.
	- a profile button. The text on the button is the display name of the user. Next to the name, there's a generic picture of the upper half of person. We may want to change this to a profile picture in the future. Clicking the button provides a drop down menu with the following options:
		- Edit profile
		- My profile picture
		- My user accounts
		- Privacy policy
		- User support
		- Log out
- Literature preview: An "ad" for Literature. In addition, you can see whether you're subscribed to Hidden Treasures and Mandelblomsten.

## Why are widgets important?
Not all widgets are equally important. Some are nice-to-haves that can be removed without causing an outrage. Others will definitely give rise to great discontent among our users if they were to be removed.

### Essential widgets
Widgets that are heavily in use by a majority of users are here classified as "essential". They are:

#### Calendar
- Without this, users will find it difficult to get an overview of what's happening in their local church.
- Local churches could implement their own calendar. It is for example very easy to embed a Google calendar on your website.
	- This means less work for us.
	- Plus, the local churches are completely independent of us.
	- On the flip side, users who want the calendar on their phone, now are completely dependent on local churches to provide a link for their calendar.
		- If a user wants to see events from two different churches, they must add each church calendar to their phone separately. Whether or not this is a good thing would require further investigation to tell.
	- We must make the Brunstad calendar available through an .ics link or something similar to let local churches easily include the Brunstad events in their custom calendar solution.
	- Custom solutions will lessen the "unified feel" across local sites.
- We can continue to provide calendar functionality as a widget.
	- More work for us.
	- Local churches depend on us.
	- More "unified feel" across local sites.
	- Easy for users to customize their calendar that they use on their phone.

**Conclusion:** Local sites need a calendar. Whether BCC should provide that functionality or not must be decided.

#### Top bar
I'm actually not sure how most people use this widget, but some common use cases are probably:
- Finding a local church site: Let's say you want to go the the Exter site for whatever reason. How do find that site? Unless you happen to know the url, you would search for it somewhere. I guess you might be able to find it with Google, but it's probably a lot easier to start typing "Exter" in the search box in the top bar. The auto suggestion would quickly display Exter.
- Go to a local site you have visited a lot: The default order of the local sites shown when the search box is active, but empty is specific to each user. It shows the most visited sites on the top. This makes it easy (by use of the top bar) for a user to navigate between sites they visit often.
- Search for edifying content: you want to find a song or an article. You go to the top bar and type the search string. You then select where you want to search: bmm or literature. (We should improve the ux of search.)
- Go to portal.bcc.no from a local site: press the home button. Not sure how many actually use this, but it's a simple enough feature to have, and it doesn't really hurt to have it there.
- Edit your profile
- Log out
- Search for contact information of other members
- Search for news articles from your local church or the portal

**Conclusion:** Keep the top bar. Improve the search functionality.

### Nice-to-have widgets
Widgets that definitely are appreciated by users, but that users wouldn't be completely bummed out by losing.

#### Birthday
Not much to say here. It's a nice-to-have, but nothing essential.

#### Search
In this context "search" means the search bar that finds contact info and news articles. As a stand-alone widget, it's most assuredly not essential IF we have the same functionality in the top bar search box. It is, however, essential to have that functionality *somewhere*, and the top bar search box seems like a nice place to put it. I would go so far as to say that it probably best to remove the search widget and let the top bar take care of search.

#### TV guide
A very obvious link to the BTV site is alredy present on the portal. Once your on the BTV site, it's fairly straight forward to find their TV guide. This means it's perfectly doable for users to see the program for BTV if they wish. A TV guide widget would still be nice to have, though.

#### Literature preview
This is only used on the portal. I'm sure it increases traffic to the literature site somewhat, but I don't have the data to support that. It seems like a simple enough thing to keep around, but it's not the end of the world if it disappears.
