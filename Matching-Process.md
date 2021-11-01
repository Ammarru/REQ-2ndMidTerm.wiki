# Matching Process
The Matching Process takes place on the (Feed)main page once the user logs into the application. Then on the page, it shows the user a list of potential matches for them based on their location, the last location they have been active on, and the time they have been active on the app. 

During the signup process, it is compulsory for the user to provide their location. User should accept permission of their geographic-location in the app in order to get the closet Potential Matches from their location. If they don't provide us with any information at all, then they can not access the app as the it heavily relies on the user's location.

The user has the choice to accept or deny the 'Potential Match'.

# Filtering Algorithm
The criteria's that are taken into consideration is age, gender and city, for the user's to be able to choose and filter their potential matches list to their preferences.

# Sorting Algorithm

Your comparison inside the sort will: A (distance from you),B(last seen online) are in highest to lowest priority

Compare Element 1's A with Element 2's A
If greater or less return result
Else Compare B
If greater or less return result

This can be extrapolated to A..n criteria with a simple loop.

For Each Criteria in list of Criteria
Compare Element 1's Criteria with Element 2's
If greater or less return result
Else continue 
Return equal
