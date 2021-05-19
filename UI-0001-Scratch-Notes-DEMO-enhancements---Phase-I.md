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

TBD

### c. Loading indicator

A loading indicator will be considered nice-to-have for this iteration. See Known Limitations 2 & 3.




## Known Limitations

This is demoware on a truncated time schedule.


1. a quick and dirty EventEmitter was used to give components the ability to share state. It's a snapshot of some old code from a blog post, pasted into the feature branch. This is an anti pattern and creates Ian unnecessary maintenance point.
https://lolahef.medium.com/react-event-emitter-9a3bb0c719

A better solution would include a FE architectural design for sharing state. If needed, a FOSS lib from npmjs would be added. Its selection would be based on clean licensing, robust adoption, and code review.

2. List retrieval and display will not scale. There is no pagination, so the UI will inevitably become unresponsive or exhibit undefined behavior.

3. Once the API and UI fix list retrieval and display, the Filter feature will become troublesome as implemented. It would operate only on the subset of data that are present client-side. The resulting behavior would be misleading.










