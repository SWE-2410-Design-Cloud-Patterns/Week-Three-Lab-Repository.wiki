
## Design & Implementation
- [ ] Begin by sketching a minimal solution diagram (or another diagram if required by your instructor) that illustrates the 
Observer pattern for the challenge you are implementing. As you sketch this diagram, think about how the responsibilities of 
the classes will change.

- [ ] Plan to make only minimal edits to the existing classes, inserting all new responsibilities into new classes, and only 
adding minimal code to tie the existing classes to the new ones. Note that it IS OK to extend existing responsibilities of the 
existing classes. For example:
  - [ ] It is fine to extend existing classes or add associations to existing classes.
  - [ ] It is likely that you will need to add calls to ```notifyObservers``` in existing methods.
  - [ ] You may find it necessary to add getters to existing classes so other code can access private data. But do avoid the following:
    - [ ] Adding any GUI responsibilities to code in the actors folder
    - [ ] Writing event handlers that use instanceof; you will likely need to use instanceof when you set up the initial observers, 
    but the observer handlers should not need to do this.