## Merchants-registration-and-billing project peer review

We are reviewing the project Merchants-registration-and-billing. Their project purpose is to upgrade the existing page http://soodustused.liige.ee/. The main goal is to automate the page creation process and to provide instant billing via a bank link. Additional goal of this project is to redesign the search page so it's in accordance with good user interface design guidelines.

In this peer review the following is examined. We are conducting our analysis based on 3. iteration release notes.
* Code review
* Installation Test
* Acceptance Test

## Code review
**Some good recommendations:**

1. In a case where the function purpose is unclear we recommend writing comments before the function.<br>
2. Variables should be defined in one specific language for greater clarity (i.e not in Estonian and in English).<br>
3. Variable names should be defined only in one following style: camelCase or snake_case.<br>
4. Keep the amount of empty lines to the minimum.<br>
5. Keeping commented-out code isn't really necessary, since CVS keeps old versions, so it should be safe to delete 

Other than that, we did not find any logic flaws or design errors. 

## Installation Test
We found a minor problem, that in the link for XAMPP, the current version has already gone up to PHP 7.0.13. So in the wiki, there should be "PHP 7.0.9 or newer" or provide a link specifically for 7.0.9.
****
Following the steps in the build process and deployment we and got the application up and running successfully on both windows and linux platforms. 

## Acceptance Test
Since the local version of the code does not support sending emails, we used the test environment on the server.
We are assessing the two use cases and related functional requirements to the use cases that are described in the release notes page. 

One problem is that it is unclear what are the core use cases and what is the main workflow. We recommend to describe this in the wiki.

**Use case: Registering an account** - 
1. When we registered for the first time by following the steps in the use case, after clicking "Liitu" only "pole kodu" was displayed and it was confusing whether the registration was successful or not. Only after opening the URL, where our page is supposed to be, we could confirm that the page was indeed created.

When we registered for the second time, then after clicking "Liitu", a confirmation of the successful registration was displayed, and we understood right away that the page was created. 

That means there is a bug in this use case, because the first time "pole kodu" was displayed, although, the page was created. Other postconditons worked as described in the use case. <br><br>
2. Registration process does not handle refusal of the Terms and Conditions, nor is this described in the use case and functional requirements. We highly recommend changing this field to mandatory due to possible legal issues in the future. Doing this will also make it needless to handle this in the use case and functional requirements. <br><br>
3. Minor details: We would recommend taking this "postcondition": "If the CO decides to cancel the registration process, no changes will be made in the database" and describing this as an extension in the use case since it's an action flow and not specifically a post condition. As well as keeping the main actor name constant throughout the use case (not "CO" and then "visitor") since it can get a little confusing for readers - for example you can once define CO as an actor and then use it from then on. 

**Use case: Administrator checks bills and CO's** - When preconditions were fulfilled, it was very hard to find the "Kliendid ja Arved" button, because there wasn't such icon on the left edge menu as described (in the local version the menu is a bit different and we could see the icon with text). The functionality that is described in this use case is displayed under settings menu button. We recommend to find a better icon for that button and perhaps also add describing text when hovering over the icon. <br> Minor details: What comes to use case description we recommend not using the button names and User Interface specifics in the flows as this can vary and create confusion among readers, use cases' flow should be precise but not describe UI specifics (best practice). <br>
No functional problems were found with this use case.