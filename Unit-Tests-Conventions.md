1. Unit Tests should be written for each new/updated method in the same branch/PR.
2. Unit Tests should cover all possible variant of method work.
3. Unit Tests should implement AAA design (Arrange-Act-Assert)
4. Unit Tests are made inside UnitTests project, with MSTest framework.
5. Unit Tests should use Mock data instead of real data for testing consistency.

Naming conventions:
* All tests made in the branch should be in the UnitTests/{branch-name} folder.
* Each test class should contain only test for 1 tested method and should have the same name as the tested method.
* All classes mentioned in previous paragraph should be nested inside partial class {branch-name}
* Name for each test method should follow the pattern: {Parameters given}_{Expected result}