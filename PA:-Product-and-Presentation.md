TasteBuds helps people build a community of diverse, healthy and tasty eating habits.

## A9: Product

TasteBuds is a web application for a social network that enables people to share cooking recipes with the world. The main stakeholders of this platform are the producer and the consumer, and a user may be both. The producers look for a way to share their recipes with the world, hopefully gaining some visibility from it and possibly attracting people to their business or any other ventures they have. The consumers look for a way to find new recipes that they haven’t tried before.

### 1. Installation

The release with the final version of the source code on the group's git repository can be found [here](#). <!-- TODO -->

The group's Docker Hub image can be obtained by executing the following command:

```bash
docker pull lbaw2135/lbaw2135
```

The group's Docker Hub image can be ran by executing the following command:

```bash
docker run -it -p 8000:80 -e DB_DATABASE="lbaw2135" -e DB_USERNAME="lbaw2135" -e DB_PASSWORD="MB781648" lbaw2135/lbaw2135
```

### 2. Usage

The product can be found [here](http://lbaw2135.lbaw-prod.fe.up.pt).

#### 2.1. Administration Credentials

The main administration page can be found [here](http://lbaw2135.lbaw-prod.fe.up.pt/admin/reports).

Username         | Password
---------------- | ---------
2dukes           | 123456789
a3brx            | 123456789
rafaavc          | 123456789
TiagooGomess     | 123456789

#### 2.2. User Credentials

<!-- TODO: add more members, moderators of groups (and banned user) -->

Type            | Username                                                                              | Password  | Notes
--------------- | ------------------------------------------------------------------------------------- | --------- | -----------------------------------------------------------------------
Private member  | [caramelized_charlene](http://lbaw21gg.lbaw-prod.fe.up.pt/user/caramelized_charlene)  | 123456789 | 
Public member   | [gdeter](http://lbaw21gg.lbaw-prod.fe.up.pt/user/gdeter)                              | 123456789 | 
Public member   | [cuban](http://lbaw21gg.lbaw-prod.fe.up.pt/user/cuban)                                | 123456789 | Moderator of [Chefs Vision](http://lbaw21gg.lbaw-prod.fe.up.pt/group/3)
Private member   | [gcurvy](http://lbaw21gg.lbaw-prod.fe.up.pt/user/gcurvy)                                | 123456789 | Moderator of [Bonk a Donk Cookers](http://lbaw21gg.lbaw-prod.fe.up.pt/group/2) (public group with a lot of members)
Private member   | [badcharlene](http://lbaw21gg.lbaw-prod.fe.up.pt/user/badcharlene)                                | 123456789 | Moderator of [Back To The Basics](http://lbaw21gg.lbaw-prod.fe.up.pt/group/1) (private group with member requests)
Public member   | [gmiddle](http://lbaw21gg.lbaw-prod.fe.up.pt/user/gmiddle)                            | 123456789 | Member of [Chefs Vision](http://lbaw21gg.lbaw-prod.fe.up.pt/group/3)
Private member  | [larboardg](http://lbaw21gg.lbaw-prod.fe.up.pt/user/larboardg)                        | 123456789 | Has made three posts

### 3. Application Help

<!-- TODO -->
> Describe where help has been implemented, pointing to working examples.  

### 4. Input Validation

<!-- TODO -->
> Describe how input data was validated, and provide examples to scenarios using HTML validation and server-side validation.  

### 5. Check Accessibility and Usability

<!-- TODO -->
> Provide the results of accessibility and usability tests (as PDF files included in the submitted ZIP file on Moodle), using respectively the following checklists:  
> https://ux.sapo.pt/checklists/acessibilidade/  
> https://ux.sapo.pt/checklists/usabilidade/  

### 6. HTML & CSS Validation

<!-- TODO -->
> Provide the results (as PDF files included in the submitted ZIP file on Moodle) of the validation of the HTML and CSS code using the following tools:  
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/  

### 7. Revisions to the Project

- Recipes don't have visibility anymore, their visibility is calculated as follows:
    - If the recipe was posted in a group its visibility is the same as the group
    - Otherwise, the recipe has the same visibility as its author

### 8. Implementation Details

#### 8.1. Libraries Used

Library name                             | Description           | Example
---------------------------------------- | --------------------- | -------
[Font Awesome](https://fontawesome.com/) | Font and icon toolkit | [link](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/blob/master/src/resources/views/layouts/app.blade.php)
[Bootstrap](https://getbootstrap.com/)   | Free and open-source CSS framework directed at responsive, mobile-first front-end web development | [link](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/blob/master/src/resources/views/layouts/app.blade.php)
[Laravel](https://laravel.com/)          | Free and open-source PHP web framework intended for the development of web applications | [link](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/tree/master/src)

#### 8.2 User Stories

US Identifier | Name                              | Module | Priority | Team Members               | State
------------- | --------------------------------- | ------ | -------- | -------------------------- | ---------
US11          | See home                          | M04    | high     | **Rafael**                 | 100%
US16          | Read reviews                      | M02    | high     | **Rafael**                 | 100%
US17          | View a recipe                     | M02    | high     | **Alexandre**, **Rafael**  | 100%
US21          | Sign-in                           | M01    | high     | **Tiago**                  | 100%
US22          | Sign-up                           | M01    | high     | **Alexandre**              | 100%
US39          | Post a recipe                     | M02    | high     | **Alexandre**, **Tiago**   | 100%
US310         | Sign out                          | M01    | high     | **Tiago**                  | 100%
US41          | Update a recipe                   | M02    | high     | **Rui**                    | 100%
US42          | Delete a recipe                   | M02    | high     | **Alexandre**, **Rafael**  | 100%
US315         | Save recipe                       | M02    | medium   | **Rafael**                 | 100%
US15          | View public profiles              | M02    | high     | **Alexandre**              | 100%
US31          | Edit profile                      | M01    | high     | **Alexandre**              | 100%
US36          | Change visibility of profile      | M01    | high     | **Alexandre**              | 100%
US32          | Delete profile                    | M01    | high     | **Alexandre**              | 100%
US94          | Sign out                          | M05    | high     | **Tiago**                  | 100%
US12          | Search                            | M02    | high     | **Rui**                    | 100%
US37          | Create comment                    | M02    | high     | **Rafael**                 | 100%
US38          | Rate a recipe                     | M02    | high     | **Rafael**                 | 100%
US34          | Follow users                      | M02    | high     | **Rui**                    | 100%
US35          | View private profiles             | M02    | high     | **Tiago**                  | 100%
US14          | See about                         | M04    | high     | **Tiago**                  | 100%
US19          | View Frequently Asked Questions   | M04    | low      | **Tiago**                  | 100%
US62          | See group posts                   | M02    | high     | **Alexandre**              | 100%
US311         | Create Groups                     | M02    | high     | **Tiago**                  | 100%
US72          | Edit group                        | M02    | high     | **Tiago**                  | 100%
US13          | Filter                            | M02    | high     | **Rafael**                 | 100%
US33          | Accept requests to follow         | M01    | high     | **Rui**                    | 100%
US312         | Send group membership requests    | M02    | high     | **Alexandre**              | 100%
US313         | Join public groups                | M02    | high     | **Alexandre**              | 100%
US95          | Access private groups             | M02    | medium   | **Alexandre**              | 100%
US71          | Ban people from the group         | M02    | high     | **Rafael**                 | 100%
US73          | Manage membership requests        | M02    | high     | **Rafael**                 | 100%
US93          | Ban users                         | M05    | high     | **Rui**                    | 100%
US92          | Comment or review removal         | M05    | high     | **Rui**                    | 0%
US61          | Post to group                     | M02    | high     | **Tiago**                  | 0%
US63          | Exit group                        | M02    | high     | **Alexandre**              | 0%
US91          | Post removal                      | M05    | high     | **Rafael**                 | 100%
US314         | View suggested recipes (feed)     | M02    | medium   | **Tiago**                  | 0%
US316         | Send and receive direct message   | M03    | medium   | **Rafael**, **Rui**        | 0%
US51          | Update comment                    | M02    | medium   | **Rafael**                 | 50%
US52          | Remove comment                    | M02    | medium   | **Rui**                    | 0%
US74          | Remove comments or posts          | M02    | medium   | **Alexandre**              | 0%
US25          | Recover my account                | M01    | low      | **Tiago**                  | 90%
US110         | Share recipe                      | M02    | low      | **Alexandre**              | 0%
US98          | Remove user ban                   | M05    | low      | -                          | -
US75          | Add a moderator                   | M02    | low      | -                          | -
US18          | View similar recipes              | M02    | low      | -                          | -
US317         | Block a user                      | M02    | low      | -                          | -
US97          | Manage Frequently Asked Questions | M05    | low      | -                          | -
US64          | Search group                      | M02    | low      | -                          | -
US65          | Filter posts in the group         | M02    | low      | -                          | -
US318         | Add ingredient                    | M02    | low      | -                          | -
US96          | Approve or reject new ingredient  | M05    | low      | -                          | -
US23          | Sign-up using external API        | M01    | low      | -                          | -
US24          | Sign-in using external API        | M01    | low      | -                          | -
US99          | Manage banishments                | M05    | low      | -                          | -
US81          | Request unban                     | M01    | low      | -                          | -
US319         | Verify my account                 | M01    | low      | -                          | -

---

## A10: Presentation
 
> This artefact (A10 - Product Presentation) must be submitted as a PDF on Moodle.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).  

> URL to the product: http://lbaw21gg.lbaw-prod.fe.up.pt  

### 2. Video presentation

> Screenshot of the video plus the link to the lbaw21gg.mp4 file  

> - Upload the lbaw21gg.mp4 file to the video uploads' [Google folder](https://drive.google.com/drive/folders/1HDNOZ4y834m7pXgJ0XjNa_ZC26e9-Xge?usp=sharing "Videos folder"). You need to use a Google U.Porto account to upload the video.
> - The video must not exceed 2 minutes.

---

## Revision history

No changes made after the first submission.

---

GROUP2135, XX/05/21

Alexandre Abreu, [up201800168@fe.up.pt](mailto:up201800168@fe.up.pt)

Rafael Cristino, [up201806680@fe.up.pt](mailto:up201806680@fe.up.pt)

Rui Pinto, [up201806441@fe.up.pt](mailto:up201806441@fe.up.pt) (Editor)

Tiago Gomes, [up201806658@fe.up.pt](mailto:up201806658@fe.up.pt)