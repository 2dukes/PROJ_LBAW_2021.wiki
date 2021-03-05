# ER: Requirements Specification Component

TasteBuds helps people build a community of diverse, healthy and tasty eating habits.

## A1: TasteBuds

The purpose of this project is to develop a web application for a social network that enables people to share cooking recipes with the world. The main stakeholders of this platform are the producer and the consumer, and a user may be both. The producers look for a way to share their recipes with the world, hopefully gaining some visibility from it and possibly attracting people to their business or any other ventures they have. The consumers look for a way to find new recipes that they haven’t tried before.

Technology is always evolving to improve and facilitate people’s lives. Cooking is one of the things we do every day, and it would be useful to have a tool to ease the task of remembering all the cooking recipes while helping people diversify and improve their diet. This application enables the formation of a community where people help each other to create even better recipes.

The website has a responsive and intuitive design, where all users can share recipes that can be private, visible to followers or public. These recipes can include text, links, photos or videos. The user can create an account in the website and then authenticate himself with a username and password. Recipes are tagged and can be searched, filtered, sorted and saved to the favourites list. This also allows users to give a list of the ingredients they have at home and filter for recipes that need only them. A recommendation algorithm is used to order recipes by default in the user feed. Users can view, comment and review posts when the necessary permissions are met.

Users can follow accounts and set their profile as private so people need their confirmation to follow. They can also create public and private groups where users can easily share recipes with specific friends. The users can also send direct messages with each other to communicate.

In our project, we have different types of users. The visitor will be able to navigate through the website, look up other people’s profiles and public recipes but not comment or create posts and send messages. The authenticated user will have the ability to comment and create posts, send messages, perform reviews on recipes and access his profile menu and change his personal information. The group moderators will have the ability to manage their groups. Lastly, we have the administrator that is responsible for the management of the entire website, this account won’t have the ability to create, comment or make a review about a post but it will have the possibility to remove offensive content.

## A2: Actors and User stories

This artifact contains the specification of the actors and possible relations between them, user stories, and some project requirements, serving as agile documentation. 

### 1. Actors

![](https://i.imgur.com/CAWnkzE.jpg)


Figure 1: Actors.

Identifier          | Description | Examples
------------------- | ----------- | -----------
User                | Has access to public information and can perform actions such as search and view recipes. | n/a
Visitor             | Unauthenticated user that can sign-up or sign-in in the website. | n/a
Member  | User that has authenticated. Can post, comment other posts, follow people and participate in groups. | johndoe
Post Author              | Creator of a post. Can edit the post and remove it. | gordonramsay
Comment Author      | Creator of a comment. Can edit the comment and remove it. | foodcritic123
Group User          | Member of a group. Can create and interact with posts shared to the group. | averagejoe
Group Moderator     | Member of a group who can remove members and remove inappropriate content, as well as add other moderators. | averagejoe
Banned User         | User that has been banished from the website. Upon authentication, no action is allowed (except that of a a regular user). | trump
Administrator       | Can delete inappropriate content, banish users and manage accounts and posts. | admin
Google API          | External APIs that can be used to sign up or authenticate into the system. | Google Sign In for Websites

Table 1: Actors' description.

### 2. User Stories

For the TasteBuds system, consider the user stories that are presented in the following sections. 

#### 2.1 User

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US11       | See home                   | high     | As a *User*, I want to access home page, so that I can see a brief website's presentation.
US12       | Search                     | high     | As a *User*, I want to search for specific posts or users, so that I can view the information I want.
US13       | Filter                     | high     | As a *User*, I want to filter and sort the results of a search, so that I can find information more easily.
US14       | See about                  | high     | As a *User*, I want to access the about, so that I can see a complete website's description.
US15       | View public profiles       | high     | As a *User*, I want to view all pubic profiles, so I can get their information and recipes.
US16       | Read reviews               | high     | As a *User*, I want to read all reviews of a post, so that I know what other people think about it.
US17       | View a recipe              | high     | As a *User*, I want to view all information of a single public recipe, so that I get the information I want.
US18       | View similar recipes       | low   | As a *User* I want to view similar recipes on a recipe's page, so that I can discover new recipes I may like.
US19       | Client support             | low      | As a *User*, I want to access a page that gives help information, so that I can clear up doubts.
US110       | Share recipe               | low      | As a *User*, I want to share a public recipe in other social media.
 
Table 2: User's user stories

#### 2.2 Visitor

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US21       | Sign-in                    | high     | As a *Visitor*, I want to anthenticate into the system, so that I can access provileged information.
US22       | Sign-up                    | high     | As a *Visitor*, I want to register myself into the system, so that I can authenticate myself into the system.
US23       | Sign-up using external API | low      | As a *Visitor*, I want to register a new account linked to my external account, so that I can access privileged information.
US24       | Sign-in using external API | low      | As a *Visitor*, I want to sign-in through my external account, so that I can authenticate myself into the system.
 
Table 3: Visitor's user stories

#### 2.3 Member

Identifier | Name                          | Priority | Description
---------- | ----------------------------- | -------- | ------------
US31       | Edit profile                  | high     | As a *Member*, I want to edit my profile, so that I can update my information.
US32       | Delete profile                | high     | As a *Member*, I want to delete my account, so that I can erase all my information on the website.
US33       | Accept requests to follow     | high     | As a *Member, I want to accept or decline a request to follow my profile from other users, so that I can choose who can see my recipes.
US34       | Follow users                  | high     | As a *Member*, I want to follow other users so I can see what they post on my feed.
US35       | View private profile          | high     | As a *Member*, I want to view the private profile of the people I follow, so that I can see their information and posted recipes.
US36       | Change visibility of profile  | high     | As a *Member*, I want to choose to have my profile public or private, so that I can feel that my privacy is beeing respected.
US37       | Create comment                | high     | As a *Member*, I want to comment a recipe post or another comment, so that I can give feedback of the recipe for other users.
US38       | Rate a recipe                 | high     | As a *Member*, I want to give a rate to a recipe from 0 to 5, so that other users can search for the most liked recipes.
US39       | Post a recipe                 | high     | As a *Member*, I want to post recipes in my profile, so that other users can see it.
US310      | Sign out                      | high     | As a *Member*, I want to sign out of the system, so that I can close my account.
US311      | Send group membership requests    | high     | As a *Member*, I want to be able to send membership requests to private groups, so I have the chance to be a part of them.
US312      | View suggested recipes        | medium     | As a *Member*, I want to view suggested recipes on the homepage, so that I can discover new recipes I may like.
US313      | Save recipe                   | medium   | As a *Member*, I want to add a recipe to my favorite's list, so that I can view it in the future more easily.
US314      | Direct message                | medium   | As a *Member*, I want to send a direct message to a person I follow, so that we can have a private chat.
US315      | Block a user                  | low      | As a *Member*, I want to block a user, so that we cannot see each other's profile.
US316      | Add ingredient                | low      | As a *Member*, I want to add ingredients to the website's database, so that I can use them in my recipes.
US317      | Verify my account             | low      | As a *Member*, I want to verify my identity, so that people can be sure that I am the real celebrity, chef or influencer they want to follow.

Table 4: Member's user stories

#### 2.4 Post Author

Identifier | Name                        | Priority | Description
---------- | --------------------------- | -------- | ------------
US41       | Update a recipe             | high     | As an *Author*, I want to update a recipe's post, so that I can fix mistakes I may have committed when entering its information or add missing information.
US42       | Delete a recipe             | high     | As an *Author*, I want to delete a recipe, so that it's no longer in the website's database.
US43       | Change visibility of recipe | high     | As an *Author*, I want to change the visibility of a recipe, so that I can choose the users who can see it.
 
Table 5: Author's user stories

#### 2.5 Comment Author

Identifier | Name           | Priority | Description
---------- | -------------- | -------- | ------------
US51       | Update comment | medium   | As an *Comment Author*, I want to update my comments, so that I can fix mistakes or address more things in it.
US52       | Remove comment | medium   | As an *Comment Author*, I want to remove comments I made, so that I can act if I regret posting one.

Table 6: Comment author's user stories

#### 2.6 Group User

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US61       | Post to group              | high     | As a *Group user*, I want to post to the group so that I can share recipes with the other members.
US62       | See group posts            | high     | As a *Group user*, I want to view all the posts in the group, so that I can see what other people shared with me.
US63       | Search group               | high     | As a *Group user*, I want to search for specific posts or users, so that I can view the ones I am interested in.
US64       | Exit group               | high     | As a *Group user*, I want to be able to exit a group I no longer want to be in, so that I can have a choice.
US65       | Filter posts in the group  | medium     | As a *Group user*, I want to filter the posts in the group, so that I can find information more easily.
 
Table 7: Group user's user stories

#### 2.7 Group Moderator

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US71       | Ban people from the group  | high     | As a *Group moderator*, I want to be able to ban bad group members, so that the group can be as prolific as possible.
US72       | Change group information   | high     | As a *Group moderator*, I want to to be able to change the group, so that it is up to date.
US73       | Change group visibility    | high     | As a *Group moderator*, I want to be able to change the group's visibility, so that we can choose whether it should be private or public after creating it.
US74       | Administer membership requests       | high   | As a *Group moderator*, I want to be able to accept or reject membership requests, so that I can let people enter the group.
US75       | Remove comments or posts   | medium   | As a *Group moderator*, I want to delete posts os comments made by other users that do not follow the group rules.
US76       | Add a moderator            | medium   | As a *Group moderator*, I want to be able to add more moderators, so that they can help in the task of keeping the group clean.
 
Table 8: Group moderator's user stories

#### 2.8 Banned User

Identifier | Name          | Priority | Description
---------- | --------------| -------- | ------------
US81       | Request unban | low      | As a *Banned User*, I want to request unban, so that I can solve wrong bans and recover my account.
 
Table 9: Banned user's user stories

#### 2.9 Administrator

Identifier | Name                             | Priority | Description
---------- | -------------------------------- | -------- | ------------
US91       | Post removal                      | high     | As an *Administrator*, I want to remove a post, so that faulty entries in the database are deleted.
US92       | Comments removal                  | high     | As an *Administrator*, I want to remove a comment in the database, so that inadequate and spamming content gets wiped.
US93       | Review removal                    | high     | As an *Administrator*, I want to remove a review in the database, so that inappropriate content gets wiped.
US94       | User ban                          | high     | As an *Administrator*, I want to banish users, so that toxic users leave the website.
US95       | Admin sign out                   | high     | As an *Administrator*, I want to sign out of the system, so that I can close my account.
US96       | Approve or reject new ingredient  | medium   | As an *Administrator*, I want to have the ability to accept or reject an ingredient, so that tastiest recipes can be cooked.
US97       | Access private groups             | medium   | As an *Administrator*, I want to check private groups, so that I can keep the order and respect on the website. 
US98       | Manage FAQ                        | low      | As an *Administrator*, I want to add, edit and remove a question, so that it's kept always updated. 
US99       | Check user messages               | low     | As an *Administrator*, I want to see user messages, so that fake users can be identified.
US910      | Remove user ban                   | low      | As an *Administrator*, I want to unban a user, so that he can post and view recipes again.
US911      | Manage bannishments               | low      | As an *Administrator*, I want to see the appeals made by banned users, so that I review their requests and rethink my decision.

Table 10: Administrator's user stories

### 3 Supplementary requirements

#### 3.1 Business rules
Identifier | Name                   | Description
---------- | ---------------------- | ------------
BR01       | Single Rating          | An authenticated user can only rate a recipe once.
BR02       | Recipe Score           | The score of a recipe is the average of its reviews.
BR03       | User Score             | The score of users is the average of their recipes' scores.
BR04       | User Ban               | The administrator will be able to ban an user from the website if for some reason he's considered not trustworthy.
BR05       | User account deletion  | A user can opt to delete his account and consequently all the personal info related to it gets wiped.
BR06       | Unbiased Review        | An authenticated user can only review recipes posted by others
BR07       | Ban Lift               | Every banned user has the right to submit an appeal to be reviewed by the administrator.
BR08       | Post removal           | When a post is deleted either by its creator or by the administrator then all the subsequent comments or reviews are removed as well.
BR09       | Comment removal        | When a comment is deleted either by its creator or by the administrator then all the subsequent comments are removed as well.
BR10       | Review date            | The date of a review must be after the post's creation date.

Table 11: Business Rules

<!--A user can opt to delete his account and consequently all the info related to its profile gets wiped, as well as their direct messages, but the comments and posts are marked as made by a "deleted user". **(?)**-->

#### 3.2 Technical requirements

Identifier | Name                | Description
---------- | ------------------- | ------------
TR01       | Availability        | The system must be available 99 percent of the time in each 24-hour period.
TR02       | Accessibility       | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use.
TR03       | Usability           | The system should be simple and easy to use.
TR04       | Performance         | The system should have response times shorter than 2s to ensure the user's attention.
TR05       | Web application     | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP).
TR06       | Portability         | The server-side system should work across multiple platforms (Linux, Mac OS, etc.).
TR07       | Database            | The PostgreSQL 13 database management system must be used.
TR08       | Security            | The system shall protect information from unauthorised access through the use of an authentication and verification system.
TR09       | Robustness          | The system must be prepared to handle and continue operating when runtime errors occur.
TR10       | Scalability         | The system must be prepared to deal with the growth in the number of users and their actions.
TR11       | Ethics              | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it).

Table 12: Technical requirements

The three most important technical requirements are:
- __Usability__: The website must very simple and easy to use so customers can use the website without losing time trying.
- __Accessibility__: The website must allow every user to access its contents regardless of any handicap.
- __Ethics__: The ethical responsability of the website is taken very seriously so users know TasteBuds cares about them.

#### 3.3 Restrictions

Identifier | Name          | Description
---------- | ------------- | ------------
C01        | Deadline      | The system should be ready to be used by the end of the semester.

Table 13: Restrictions

---


## A3: User Interface Prototype

> Brief presentation of the product.  
> Brief presentation of the artefact goals.


### 1. Interface and common features

> Screenshots highlighting the main elements of the interface, for desktop and mobile.


### 2. Sitemap

![](https://i.imgur.com/QBiRlGj.jpg)

### 3. Storyboards

> Storyboards for the main use cases of the system.  
> Do not include trivial use cases.


### 4. Interfaces

> Screenshots, structured in subsections, including a reference, a description and a URL to the working version.

#### UI01: Home

#### UI02: About


### 4. Hand-made materials

> Include digitization of the hand-made materials, particularly the wireflows. 


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUP2135, DD/MM/2021

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...