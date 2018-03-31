**Test ID:** #

**Title:** Title

**Related Requirements:** x.x.x.x

**Designed By:** Name Surname

**Pre-Conditions:**
1. Condition 1
2. Condition 2

| STEPS | ACTIONS | INPUT DATA | EXPECTED OUTPUT | ACTUAL OUTPUT | RESULT |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | - | - | - | ? | ? |
| 2 | - | - | - | ? | ? |
| 3 | - | - | - | ? | ? |


**Post-Conditions:**
1. Condition 1
2. Condition 2

***

**Test ID:** #

**Title:** Sign-Up (Success)

**Related Requirements:** 1.2.1

**Designed By:** Ferhat Melih Dal

**Scenario:** Guest wants to sign-up


**Pre-Conditions:**
1. This is a guest user.
2. The user has not signed-up before.

| STEPS | ACTIONS | INPUT DATA | EXPECTED OUTPUT | ACTUAL OUTPUT | RESULT |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Guest presses Sign-Up button | - | Sign-Up form appears | ? | ? |
| 2 | Guest fills the form with appropriate information | Melih Dal, crazy_cmpeboy_1863, email: melih.dal@boun.edu.tr, pswrd: ACollectionOfHistorySince_1966_ToThe_PresentDay#  | - | ? | ? |
| 3 | Guest adds a profile picture | - | Picture is accepted. | ? | ? |
| 4 | Guest presses the Sign_Up button | - | Guest is now a registered user. She is navigated to Homepage. | ? | ? |


**Post-Conditions:**
1. Homepage is open with user info displayed
2. User can now login using username and password that was entered


***

**Test ID:** #

**Title:** Sign-Up (FAIL)

**Related Requirements:** 1.2.1

**Designed By:** Ferhat Melih Dal

**Scenario:** A member wants to sign-up


**Pre-Conditions:**
1. This is a guest user.
2. The user has an account before, but still tries to sign-up 

| STEPS | ACTIONS | INPUT DATA | EXPECTED OUTPUT | ACTUAL OUTPUT | RESULT |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Guest presses Sign-Up button | - | Sign-Up form appears | ? | ? |
| 2 | Guest fills the form with appropriate information | Melih Dal, crazy_cmpeboy_1863, melih.dal@boun.edu.tr, pswrd: ACollectionOfHistorySince_1966_ToThe_PresentDay# | - | ? | ? |
| 3 | Guest adds a profile picture | - | Picture is accepted. | ? | ? |
| 4 | Guest presses the Sign_Up button | - | There is an error message saying "You are already a member. Forgot you password?" | ? | ? |
| 5 | Guest presses types her email address | melih.dal@boun.edu.tr | - | ? | ? |
| 6 | Guest presses "I forgot my password" button. | - | - | ? | ? |

**Post-Conditions:**
1. An e-mail is sent to "melih.dal@boun.edu.tr", containing email address and reset password instructions

***

**Test ID:** #

**Title:** Sign-In

**Related Requirements:** 1.1.1

**Designed By:** Name Surname

**Pre-Conditions:**
1. User is registered.
2. User has not sign-in yet

| STEPS | ACTIONS | INPUT DATA | EXPECTED OUTPUT | ACTUAL OUTPUT | RESULT |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | User presses the Sign-In button | - | Sign-In page opens | ? | ? |
| 2 | User fills username and password info | usr_name: crazy_cmpeboy_1863, password: ACollectionOfHistorySince_1966_ToThe_PresentDay#  | - | ? | ? |
| 3 | User presses to sign in button | - | User is navigated to the Homepage | ? | ? |


**Post-Conditions:**
1. User specific content is retrieved to homepage