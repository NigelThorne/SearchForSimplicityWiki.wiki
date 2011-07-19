Developers are required to create automated tests to verify and lock in the expected behaviour of any code they write. To achieve this we employ two level of testing, Unit and Integration.

## Unit Tests

Unit tests are focused on ensuring the building blocks of the code are working correctly and responding to errors correctly.
Unit tests typically follow the AAA pattern

1. Arrange - Set the class under test to a known state
1. Act - Perform the action under test
1. Assert - Verify the expected behaviour occurred correctly

### What makes good unit tests?
Unit tests are either focused on Behaviour or Interaction. Do not mix these in a single test. Be careful not to test implementation details.
### Behaviour tests
Behaviour tests will set an object up in a given state, perform an action, then check the resulting state of the object under test. If the object under tests interacts with other objects, then you set up those objects to respond correctly to any calls made on them, but you are not making any assertions (or expectations) about how these objects will be interacted with. This is called "stubbing". The intent here is to only couple the unit test to the behaviour it is focused on. The goal being that "The only thing that should cause the test to fail is a change in the behaviour under test".

Do not expose internal state of object just for testing purposes. Indeed where you have the internal state exposed you should validate the design and see if you can apply the "Tell Don't Ask Principle? " When working out how to test a behaviour ask yourself "How would I know this behaviour wasn't working in a running system?". Sometimes the solution is further decomposition to smaller building blocks.

#### As an example: 

In the case of a state machine, the change in state will be reflected by it's new behaviour in the face of stimuli. Treating even a mildly complex State Machine as a single unit in this manner would make exhaustively testing difficult and error prone. However decomposing the states into separate objects, the state machines becomes something you can test through interaction tests with mock states, and the states become unit testable objects in their own rights. Note: The state machine class also becomes a reusable building block.

### Interaction tests

Interaction tests are focused on how the object under test interacts with the other objects it has access to. This is where mocking comes in. Mock objects take the place of the other objects in the interaction which are not the focus of your testing. Mock objects allow assertions to be made about how their methods are called.

#### What to mock?

DomainDrivenDesign? highlights 3 categories of object within any solution; "EntityObjects", "ValueObjects" and "ServiceObjects".
ServiceObjects? typically have no internal state and typically orchestrate changes to EntityObjects? . These are typically tested with interaction tests.
EntitiyObjects? have a semantic uniqueness, (e.g. Two instances of Person both with the person ID of 1 are representing the same entity). These are typically tested with unit tests and sometimes interactions tests.
ValueObjects? are comparable, (e.g. Red = Red , 1mm = 1mm ) Instances are interchangeable. These are tested with unit test.

When they are not the subject of the test, ServiceObjects? are always mocked, Entity Objects are usually mocked, and Value objects are never mocked (You wouldn't mock 'float' would you?).
What to test?

You should unit test all public methods of all classes and all event handlers. You need to test each method for 'happy days' behaviour and also how the it handles error conditions, invalid parameters, and incorrect method invocation order where order is important.

If you feel you have found an exception to this rule, you need to be run by a senior developer.
When you are mocking an object in one test to have a specific behaviour, you should have a matching test in all object that have that interface to show it can generate the output/behaviour you mocked it have in the other test. Doing this thoroughly will allow integration tests to focus on ensure wiring is correct and not checking for interface mismatches between components.

#### Exceptions
Any class that is not unit tested needs to be marked as IntentionallyNotUnitTested? with the provided attribute passing in the reason from the given set of accepted reasons. The list of exceptions will be agreed within the team and represented by the acceptable values of the Reason enum within the codebase.

E.g. Factory classes that have methods that just call 'new' on another class.

**Note: ** Auto-generated code should have auto-generated tests that verify the intended behaviour, and so is not a valid reason.

## Integration Tests
Unit testing ensured the building blocks are working correctly. Integration tests are focused on ensuring the building blocks are wired together correctly, not to exhaustively verify the behaviour of the system.
Integration tests rely on several units working together, and are therefore by definition more brittle than unit tests. Again the focus should be on external behaviour and not implementation details.