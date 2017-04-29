The task was to check the test code coverage after the other team created more unit tests.
The initial state:
![Coverage](https://cdn.discordapp.com/attachments/296641167720710145/307957390836498442/unknown.png "coverage")

#11 has been fixed by elminainos
  * TestForNullAttribute
     * Checking if passed null is handled correctly.
     * Assertion for false.

#10 has been fixed by Somakex
  * TestForSkippingDomain
     * Checking if validation is correct with an invalid email and the top level domain's value at false.
     * Assertion for false.

Results after project:
![Coverage](https://cdn.discordapp.com/attachments/296641167720710145/307963798587965440/unknown.png "final result")