
## Design Requirements
- [x] Begin by sketching a minimal solution diagram (or another diagram if required by your instructor) that illustrates the 
Observer pattern for the challenge you are implementing. As you sketch this diagram, think about how the responsibilities of 
the classes will change.

- [x] Plan to make only minimal edits to the existing classes, inserting all new responsibilities into new classes, and only 
adding minimal code to tie the existing classes to the new ones. Note that it IS OK to extend existing responsibilities of the 
existing classes. For example:
  - [x] It is fine to extend existing classes or add associations to existing classes.
  - [x] It is likely that you will need to add calls to ```notifyObservers``` in existing methods.
  - [x] You may find it necessary to add getters to existing classes so other code can access private data. But do avoid the following:
    - [x] Adding any GUI responsibilities to code in the actors folder
    - [x] Writing event handlers that use instanceof; you will likely need to use instanceof when you set up the initial observers, 
    but the observer handlers should not need to do this.

- [x] Identify where the events that are generated in the code and make those parts of your code the concrete subjects. The remainder 
of the pattern classes can be new classes.

- [x] Find out what data to pass in the operation to update the observers. Such as passing the objects being tagged, the subject that is 
producing the event, or data such as license plates.

- [x] Make sure how you are using the pattern isolates your observers and your subjects. There should be very little communication between 
your observers and your subjects.

## Constraint Requirements
Your design must satisfy the following constraints:
 - [x] The challenges should be observers, and you will need to create a subject (not TagEvent) as a separate class.
 - [x] The subject and observer cannot be the same class.
 - [x] Do ensure your design uses reasonable names. For example, a bus cannot be an event, and a painting cannot be an observer. 
Observers should be observing events, not things.
 - [x] Once you are satisfied with your design, begin the implementation. Again, be sure to only make minimal edits to the existing 
classes to tie them into the new classes you add to support the strategies. 

