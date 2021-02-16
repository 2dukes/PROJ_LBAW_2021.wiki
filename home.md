# ER: Requirements Specification Component

Helping people build a community of diverse, healthy and tasty eating habits.

## A1: TasteBuds

The purpose of this project is to develop a web application for a social network that enables people to share cooking recipes with the world.

The main stakeholders of this platform are the producer and the consumer, and a user may be both. The producers look for a way to share their recipes with the world, hopefully gaining some visibility from it and possibly attracting people to their business or any other ventures they have. They take into account reviews from the app’s users, as well as their engagement in the comment section.

The consumers look for a way to find new recipes that they haven’t tried before while being able to save them to their collection. The consumers also expect useful ways to search for new recipes, such as searching for the ingredients they have and the type of food they want.

Technology is always evolving to improve and facilitate people’s lives. Cooking is one of the things we do every day, and it would be useful to have a tool to ease the task of remembering all the cooking recipes while helping people diversify and improve their diet.

This application would enable users to share their recipes with whomever they want, as well as save recipes shared by others. This also enables the formation of a community where people help each other to create even better recipes.

The website will have a responsive and intuitive design, where all users can share recipes that can be private, visible to followers or public. These recipes can include text, links, photos and videos.

The user will be able to create an account in the website and authenticate himself with a username and password. The username must be created on sign up. After registration, the user will be able to access his account by using the platform’s login feature. There is no distinction between accounts unless you are a verified famous influencer or chef.

Users can follow accounts and set their profile as private so people need their confirmation to follow. They can also create public and private groups where users can easily share recipes with specific friends. The users can also send direct messages with each other to communicate.

Recipes are tagged and can be filtered and sorted. The search tool uses all this information together with the data and text of the publications to find the best results. That also allows users to give a list of the ingredients they have at home and filter for recipes that need only them.

Users can rate the recipe from 0 to 5 and comment on each post sharing their opinions with others when the necessary permissions are met. Users can also add publications to their favourites list.

The application has a recommendation algorithm that is used to order recipes by default in the feed of the user, but the user can also create artificial feeds with only a subset of the users they follow.

In our project, we have four types of users: the unauthenticated user, also known as a guest, the authenticated user, the moderator and the website administrator.

The guest will be able to navigate through the website, look up other people’s profiles and public recipes but not comment or create posts and send messages.

The authenticated user will have the ability to comment and create posts, send messages, perform reviews on recipes and access his profile menu and change his personal information.

The moderator will have the ability to manage specific groups by removing comments or posts, banishing people inside it and add other moderators to the group.

Lastly, we have the administrator that is responsible for the management of the entire website. This account won’t have the ability to create, comment or make a review about a post but it will have the possibility to remove offensive comments or reviews, banish people, moderate private groups **(?)** and check user messages **(?)**.


## A2: Actors and User stories

### 1. Actors

![](https://i.imgur.com/Z8NeEvB.jpg)


Figure 1: Actors.

 Identifier | Description | Examples
 ---------- | -------- | -----------
 User                | Has access to public information and can perform actions such as search and view recipes. | n/a
 Visitor             | Unauthenticated user that can sign-up or sign-in in the website. | n/a
 Administrator       | Can delete inappropriate content, banish users and manage accounts and posts. | n/a
 Authenticated User  | User that has authenticated. Can post, comment other posts, follow people and participate in groups. | n/a
 Banned User         | User that has been banished from the website. Upon authentication, no action is allowed (except that of a a regular user). | n/a
 Author              | Creator of a post. Can edit the post and remove it. | n/a
 Group User          | Member of a group. Can create and interact with posts shared to the group. | n/a
 Group Moderator     | Member of a group who can remove members and remove inappropriate content, as well as add other moderators. | n/a
 API                 | (?) | n/a

Table 1: Actors' description.

### 2. User Stories

For the TasteBuds system, consider the user stories that are presented in the following sections. 

#### 2.1 User

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US01       | See home                   | high     | As a *User*, I want to access home page, so that I can see a brief website's presentation.
US02       | See about                  | high     | As a *User*, I want to access the about, so that I can see a complete website's description.
US03       | Search                     | high     | As a *User*, I want to search for specific posts or users, so that I can view the information I want.
US04       | Filter                     | high     | As a *User*, I want to filter and sort the results of a search, so that I can find information more easily.
US05       | View a recipe              | high     | As a *User*, I want to view all information of a single public recipe, so that I get the information I want.
US06       | Read reviews               | high     | As a *User*, I want to read all reviews of a post, so that I know what other people think about it.
US07       | View similar recipes       | medium   | As a *User* I want to view similar recipes on a recipe's page, so that I can discover new recipes I may like.
US08       | Client support             | low      | As a *User*, I want to access a page that gives help information, so that I can clear up doubts.
US09       | Share recipe               | low      | As a *User*, I want to share a public recipe in other social media.
 
Table 2: User's user stories

#### 2.2 Visitor

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US11       | Sign-in                    | high     | As a *Visitor*, I want to anthenticate into the system, so that I can access provileged information.
US12       | Sign-up                    | high     | As a *Visitor*, I want to register myself into the system, so that I can authenticate myself into the system.
US13       | Sign-up using external API | low      | As a *Visitor*, I want to register a new account linked to my external account, so that I can access privileged information.
US14       | Sign-in using external API | low      | As a *Visitor*, I want to sign-in through my external account, so that I can authenticate myself into the system.
 
Table 3: Visitor's user stories

#### 2.3 Authenticated User

Identifier | Name                          | Priority | Description
---------- | ----------------------------- | -------- | ------------
US21       | View private profile          | high     | As an *Authenticated User*, I want to view the private profile of the people I follow, so that I can see their information and posted recipes.
US22       | Create comment                | high     | As an *Authenticated User*, I want to comment a recipe post or another comment, so that I can give feedback of the recipe for other users.
US23       | Rate a recipe                 | high     | As an *Authenticated User*, I want to give a rate to a recipe from 0 to 5, so that other users can search for the most liked recipes.
US24       | Change visibility of profile  | high     | As an *Authenticated User*, I want to choose to have my profile public or private, so that I can feel that my privacy is beeing respected.
US25       | Accept requests to follow     | high     | As an *Authenticated User*, I want to accept or decline a request to follow my profile from other users, so that I can choose who can see my recipes.
US26       | Edit profile                  | high     | As an *Authenticated User*, I want to edit my profile, so that I can update my information.
US27       | Delete profile                | high     | As an *Authenticated User*, I want to delete my account, so that I can erase all my information on the website.
US28       | Post a recipe                 | high     | As an *Authenticated User*, I want to post recipes in my profile, so that other users can see it.
US29       | Save recipe                   | high     | As an *Authenticated User*, I want to add a recipe to my favorite's list, so that I can view it in the future more easily.
US210      | Sign out                      | high     | As an *Authenticated User*, I want to sign out of the system, so that I can close my account.
US211      | View suggested recipes        | high     | As an *Authenticated User*, I want to view suggested recipes on the homepage, so that I can discover new recipes I may like.
US212      | Update comment                | medium   | As an *Authenticated User*, I want to update my comments, so that I can give change mistakes or address more things in it.
US213      | Remove comment                | medium   | As an *Authenticated User*, I want to remove comments I made, so that I can act if a regret posting one.
US214      | Direct message                | medium   | As an *Authenticated User*, I want to send a direct message to a person I follow, so that we can have a private chat.
US215      | Block a user                  | low      | As an *Authenticated User*, I want to block a user, so that we cannot see each other's profile.
US216      | Add ingredient                | low      | As an *Authenticated User*, I want to add ingredients to the website's database, so that I can use them in my recipes.

Table 4: Authenticated user's user stories

#### 2.4 Author

Identifier | Name                        | Priority | Description
---------- | --------------------------- | -------- | ------------
US31       | Update a recipe             | high     | As an *Author*, I want to update a recipe's post, so that I can fix mistakes I may have committed when entering its information or add missing information.
US32       | Delete a recipe             | high     | As an *Author*, I want to delete a recipe, so that it's no longer in the website's database.
US33       | Change visibility of recipe | high     | As an *Author*, I want to change the visibility of a recipe, so that I can choose the users who can see it.
 
Table 5: Author's user stories

#### 2.5 Group User

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US41       | Post to group              | high     | As a *Group user*, I want to post to the group so that I can share recipes with the other members.
US42       | See group posts            | high     | As a *Group user*, I want to view all the posts in the group, so that I can see what other people shared with me.
US43       | Search group               | high     | As a *Group user*, I want to search for specific posts or users, so that I can view the ones I am interested in.
US41       | Filter posts in the group  | high     | As a *Group user*, I want to filter the posts in the group, so that I can find information more easily.
 
Table 6: Group user's user stories

#### 2.6 Group Moderator

Identifier | Name                       | Priority | Description
---------- | -------------------------- | -------- | ------------
US51       | Ban people from the group  | high     | As a *Group moderator*, I want to be able to ban bad group members, so that the group can be as prolific as possible.
US52       | Change group information   | high     | As a *Group moderator*, I want to to be able to change the group, so that it is up to date.
US53       | Change group visibility    | high     | As a *Group moderator*, I want to be able to change the group's visibility, so that we can choose whether it should be private or public after creating it.
US54       | Add a moderator            | medium   | As a *Group moderator*, I want to be able to add more moderators, so that they can help in the task of keeping the group clean.
 
Table 7: Group moderator's user stories

#### 2.7 Banned User

Identifier | Name          | Priority | Description
---------- | --------------| -------- | ------------
US61       | Request unban | low      | As a *Banned User*, I want to request unban, so that I can solve wrong bans and recover my account.
 
Table 8: Banned user's user stories

#### 2.8 Administrator

Identifier | Name                             | Priority | Description
---------- | -------------------------------- | -------- | ------------
US71       | Admin sign out                   | high     | As an *Administrator*, I want to sign out of the system, so that I can close my account.
US72      | Admin sign in                     | high     | As an *Administrator*, I want to sign-in in the system, so that I get administrative privileges.
US73      | User ban                          | high     | As an *Administrator*, I want to banish users, so that toxic users leave the website.
US74      | Post removal                      | high     | As an *Administrator*, I want to remove a post, so that faulty entries in the database are deleted.
US75      | Comments removal                  | high     | As an *Administrator*, I want to remove a comment in the database, so that inadequate and spamming content gets wiped.
US76      | Review removal                    | high     | As an *Administrator*, I want to remove a review in the database, so that inappropriate content gets wiped.
US77      | Check user messages               | high     | As an *Administrator*, I want to see user messages, so that fake users can be identified.
US78      | Approve or reject new ingredient  | medium   | As an *Administrator*, I want to have the ability to accept or reject an ingredient, so that tastiest recipes can be cooked.
US79      | Access private groups             | medium   | As an *Administrator*, I want to check private groups, so that I can keep the order and respect on the website. 
US710     | Manage FAQ                        | low      | As an *Administrator*, I want to add, edit and remove a question, so that it's kept always updated. 
US711     | Remove user ban                   | low      | As an *Administrator*, I want to unban a user, so that he can post and view recipes again.
US712     | Manage bannishments               | low      | As an *Administrator*, I want to see the appeals made by banned users, so that I review their requests and rethink my decision.

 
Table 9: Administrator's user stories

### 3. Supplementary Requirements

> Annex including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: User Interface Prototype

> Brief presentation of the product.  
> Brief presentation of the artefact goals.


### 1. Interface and common features

> Screenshots highlighting the main elements of the interface, for desktop and mobile.


### 2. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each screen must be identified in the sitemap.  
> Multiple pages of the same screen (e.g. student profile in SIGARRA) are presented as page stacks.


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
GROUP21gg, DD/MM/2021

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...