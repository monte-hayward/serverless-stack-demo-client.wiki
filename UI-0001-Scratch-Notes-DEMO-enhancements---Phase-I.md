[Pretend this is a Github Issue. My forked repo does not have real Issues]

## Phase 1
Due to limited resources, we've scoped the feature set smaller, and identified a more robust version of these features for phase 2.

### a. Client-side list filtration
The user can type into a search input. The current client-side list will be filtered by the exact input against 
`Note.content`
This is a crude text filter. There is no inverted index, no synonyms, no "sounds like".
The most fancy matching is to make it case-insensitive (HELLO matches hello).
There is no pagination. 

Steps
- filter is empty
Expect
0..n Notes in list (entire data set, as before)

- type in filer input

Expect
With each change event, the list may stay the same, become shorter, or become empty set.
The filter is updated with each keystroke. A submit button is cosmetic.

- remove filter input
Expect
Once the value of the filter input is empty string, the entire data set of 0..n Notes are shown.


### b. Find and replace

Replace (update operations) are performed in Modal context.
The modal serves to warn the user -- you are about to change all your Notes.
It also is intended to keep the user out of edit mode while the "batch" is running.
All sorts of undefined behavior could occur if the user and add the programmatic edit queue try to update data concurrently.

### c. Loading indicator

A loading indicator will be considered nice-to-have for this iteration. See Known Limitations 2 & 3.




## Known Limitations

This is demoware on a truncated time schedule.


1. a quick and dirty EventEmitter was used to give components the ability to share state. It's a snapshot of some old code from a blog post, pasted into the feature branch. This is an anti pattern and creates Ian unnecessary maintenance point.
https://lolahef.medium.com/react-event-emitter-9a3bb0c719

A better solution would include a FE architectural design for sharing state. If needed, a FOSS lib from npmjs would be added. Its selection would be based on clean licensing, robust adoption, and code review.

2. List retrieval and display will not scale. There is no pagination, so the UI will inevitably become unresponsive or exhibit undefined behavior.

3. Once the API and UI fix list retrieval and display, the Filter feature will become troublesome as implemented. It would operate only on the subset of data that are present client-side. The resulting behavior would be misleading.


## Toward Phase II

This changes takes Scratch, previously a casual and simple text and attachment app, toward much greater complexity.
Apple MacOs Notes.app, while much more elaborate than Scratch, has no Find and Replace All functionality.
To do it well requires a much more elaborate user interface, like an IDE (e.g. Idea.app) or text editor (e.g. Sublime).
Notes.app does provide a Find and Replace within the context of a single Note.
Imo, find & replace should be removed from Scratch, or be restricted to a single Note.








