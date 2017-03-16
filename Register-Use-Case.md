Title: Register a user account

Description: The purpose of registering is to make sure the user can have a secure account. Their information will be saved and protected for ease of use for the customer to come back and when they need to, with their provided username and password, and kept as secure as possible.

Triggers: The user needs to create an account and clicks the register button.

Actors: User, Database

Preconditions: No previous account, or username used, and the need to create an account

Main Success Scenario: Added an account to be used later and saved successfully

Alternate Success Scenario: Informs the user that the password is unsafe. Informs the user that the username is already in use. Informs the user that the info provided is not true, or risky

Failed End Condition: Username already take, password does not match, unrecognizable information provided

Extensions: Create and cancel

Steps of Execution: "1. The use case begins when the user presses the ""Create Account"" button, or register button.
2. The system navigates to the register account page
3. The page will have text boxes that require information, such as ""username"", ""password"", ""confirm password"", ""email"", and ""confirm email.""
4. The ""password"" and ""confirm password"" as well as the ""email"" and ""confirm email"" must contain the same information to move forward
5. If successful, the page will go back to the login page, and say the account has been created, as well as send an email to the email address saying so.
6. If a failure has occurred, as message that says, depending on the error, ""The account could not be created due to an error"" and then highlight what was wrong. If it was the Username, a message besides the text box will say ""Username already exists, if password does not match ""the password does not match"", or if an email error ""the email does not match."" Information will not stay in the boxes after use
7. The cancel button will bring the user back to the login page."

Use Case Diagram 
![](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Register_Use_Case.xml#R3VnbctowEP0aHtuxLd%2FySCC9zLQzmaaX5FHYwmhqW4wsAuTru8KysSRoCIOhhRe8a0lenbNnV5gBGhWrjxzPZ19ZSvKB56SrARoPPM91Ihe%2BpGdde6LIrx0Zp6katHU80BfSzFTeBU1JpQ0UjOWCznVnwsqSJELzYc7ZUh82Zbn%2B1DnOiOV4SHBue3%2FRVMxqbxw4W%2F8nQrNZ82TXUXcmOPmdcbYo1fMGHppuPvXtAjdrqfHVDKds2XGhuwEaccZEfVWsRiSX2Daw1fM%2B7Lnbxs1JKQ6Z4NUTnnG%2BUFv%2FRjJaCcLB%2B7mcMgkyJ1hQVqqIxbpBCZYCQsC4Xc6oIA9znMg7S8gJ8M1EkYPlwqV6COGCrPYG6rbbh7QirCCCr2GImuBFCjGVUTfKXG7pcRtQZx1qYuXDKiOyduUtKnChgNkNErJAqgTjRI7YIHRBWJATaLAg94y4%2BH9LnhoaZ1FJqV0UIl%2FPnMA%2FI0SBBdGPSsJj4AFlYC4vF0U%2BTCC3YOdyzxQq0hc8Ifk9q%2BhGgmg8YUKwAgbk8sZtW29GLJfzxtuKs11jmNNMzhXs9PC2pW9tCLUDL9qBbngCdEML3WFaULtQ%2FcfwhheEN7LgtYVcpkPZb8FKclxVNIFtVwJzYbs7wJAVFY%2Fy%2Br0DEqntJ7Cd90EcK%2FuecAohE4m6I30lhP9YD2rMJ900p9ThktRq9gb6sCW24AnRyj1sIiOik2g2Rx0Ogh0cND5Ocmigz3oQu4hRT7hnFMJrU8A3Wh%2BKDG7r4NWsbrM3Fgo8YyHPWKjesrXQJk%2FabR%2BUOq5d%2BAZeiAspkBzguf0JVE0pnPEabyZawjr5BcIReupwUtEXPNkMkBzPZbSb%2BIPbQTAGD14I0PPmSCknYKXOnEzFXtFW0IFomX2XxvidfxrtBq6v4x3ElnajHXlj0nKMdl27Nh4m3h0qVQpTGnV1LYa6GHuXon9JKaJAV5BvnhEOlaJvlHUf9SfFY8u41cjeyp5ns4cuyp5R%2F9p138oeMiqy5%2FTHXnxKHYdar41i9HqvdcJI77ZRdOJ%2BG9hp4l0yTdq3EG3ZPjJN2kNYs1CPaXLzSr8dyR%2Fx191uTd7afDhDu23WOE%2BR%2FWf6oWueKP0jpeLeGP3Q7U0qzS73SgV%2BoV%2B1Ttw41LEOA0snYV868V4Bn1YbpBkn6TVzgGL9vV37Mq3DQdwXB%2Fb7zB0cLKrrZqA9cTcq8KO%2BugWY2zf6dcXa%2Fm2C7v4A)