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

TBD

