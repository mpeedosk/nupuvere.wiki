# Merchants-registration-and-billing project peer review

Here is the peer review of the project Merchants-registration-and-billing. This projects purpose is to upgrade the existing page http://soodustused.liige.ee/ and main goal is to automate the page creation and to provide instant billing for it by implementing a bank link. Additional goal of this project is to redesign the search page so it is in accordance with good user interface design guidelines.

In this peer review the following is examined. We are conducting our analysis according to 3. iteration release notes.
* Code review
* Installation Test
* Acceptance Test

## Code review
**Some good recommendations:**<br>
1. In a case where the function purpose is unclear we recommend writing comments before the function.<br>
2. Variables should be defined in one specific language for greater clarity (i.e not in Estonian and in English).<br>
3. Variable names should be defined only in one following style: camelCase or snake_case.<br>
4. Keep the amount of empty lines to the minimum.<br>

## Installation Test
Followed steps in build process and deployment and got the application up and running successfully.

## Acceptance Test
We are assessing the two use cases and related functional requirements to these use cases that are described in the release notes. 

One problem is that it is unclear what are the core use cases. We recommend to describe this in the wiki.


**Use case: Registering an account** - 
1. When we registered for the first time by following the steps in the use case, after clicking "Liitu" only "pole kodu" was displayed and it was confusing whether the registration worked or not. Only after opening the url, where our page is supposed to be, we could confirm that the page was created.

When we registered the second time then after clicking "Liitu", confirmation of the succesful registration was displayed, and we understood right away that the page was created. 

So there is a bug in this use case, because the first time "pole kodu" was displayed, although, the page was created. Other postconditons worked as described in the use case. <br><br>
2. Registration process does not handle refusal of the Terms and Conditions, nor is this described in the use case and functional requirements. We highly recommend changing this field to mandatory due to possible legal issues in the future. Doing this will also make it needless to handle this in the use case and functional requirements. <br><br>
3. Minor details: We would recommend taking this "postcondition": "If the CO decides to cancel the registration process, no changes will be made in the database" and describing this as an extension in the use case since it's an action flow and not specifically a post condition. As well as keeping the main actor name constant throughout the use case (not "CO" and then "visitor") since it can get a little confusing for readers - for example you can once define CO as an actor and then use it from then on. 

**Use case: Administrator checks bills and CO's** - When preconditions were fulfilled, it was very hard to find the "Kliendid ja Arved" button, because there wasn't such icon on the left edge menu as described. The functionality that is described in this use case is displayed under settings menu button. We recommend to find a better icon for that button and perhaps also add describing text when hovering over the icon. <br> Minor details: What comes to use case description we recommend not using the button names and User Interface specifics in the flows as this can vary and create confusion among readers, use cases' flow should be precise but not describe UI specifics (best practice). <br>
No functional problems were found with this use case.