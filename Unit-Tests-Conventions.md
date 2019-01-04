1. Unit Tests should be written for each new/updated method in the same branch/PR.
2. Unit Tests should cover all possible variant of method work.
3. Unit Tests should implement AAA design (Arrange-Act-Assert)
4. Unit Tests are made inside the UnitTests project, with MSTest framework.
5. Unit Tests should test only one targeted method while having dependencies mocked or stubbed.
5. Unit Tests should use Mock data instead of real data for testing consistency.

Naming conventions:
* All tests made in the branch should be in the UnitTests\{ProjectName} with the same folder hierarchy as it is in the Project.
* Each test class should contain only tests for 1 tested method and should have the same name as the tested method.
* Test classes that are related to the same tested class should be grouped inside the folder with the tested class name inside the folder hierarchy described above.
* To avoid ambiguity between unit test namespace and name of the method being tested, use the following ```using``` alias for the method that is being tested:
```csharp
using Target = {namespace of the method that is being tested}
```
* Name for each test method should follow the pattern: {Parameters given}_{Expected result}
* Avoid logic in tests

    When writing your unit tests avoid manual string concatenation and logical conditions such as ```if```, ```while```, ```for```, ```switch```, etc.
* Avoid multiple asserts

   When writing your tests, try to only include one Assert per test. Common approaches to using only one assert include:
    - Create a separate test for each assert.
    - Use parameterized tests.

    **Why?**
    - If one Assert fails, the subsequent Asserts will not be evaluated.
    - Ensures you are not asserting multiple cases in your tests.
    - Gives you the entire picture as to why your tests are failing.
    > **Note:** A common exception to this rule is when asserting against an object. In this case, it is generally acceptable to have multiple asserts against each property to ensure the object is in the state that you expect it to be in.