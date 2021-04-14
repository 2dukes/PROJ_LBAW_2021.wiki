TasteBuds helps people build a community of diverse, healthy and tasty eating habits.

## A7: High-level architecture. Privileges. Web resources specification

This artefact's goal is to document the entire website API. All routes and respective permission access, endpoints (CRUD) and HTTP request parameters will be defined here. The format of HTTP responses will also be available in this artefact.

### 1. Overview

<table>
    <tr>
        <th>M01: Authentication and Individual Profile</th>
        <td>Web resources associated with user authentication and individual profile management, includes the following system features: login/logout, registration, credential recovery, view and edit personal profile information.</td>
    </tr>
    <tr>
        <th>M02: Recipes, categories, groups and members</th>
        <td>Web resources associated with feed, upsert recipe, search results, recipes, categories, groups and members.</td>
    </tr>
    <tr>
        <th>M03: Chat</th>
        <td>Web resources associated with the private messages between members.</td>
    </tr>
    <tr>
        <th>M04: Information Pages</th>
        <td>Web resources associated with the information pages, namely the FAQ and the About pages.</td>
    </tr>
    <tr>
        <th>M05: Administration</th>
        <td>Web resources associated with the administrator pages, namely the users and reports management.</td>
    </tr>
</table>

### 2. Permissions

<table>
    <tr>
        <th>PUB</th>
        <td>Public</td>
        <td>Group of users without privileges.</td>
    </tr>
    <tr>
        <th>MBR</th>
        <td>Member</td>
        <td>Authenticated member.</td>
    </tr>
    <tr>
        <th>OWN</th>
        <td>Owner</td>
        <td>Users that are owners of the information (e.g. own profile, own recipe, own comment).</td>
    </tr>
    <tr>
        <th>MOD</th>
        <td>Moderator</td>
        <td>Users that are moderators of a group.</td>
    </tr>
    <tr>
        <th>ADM</th>
        <td>Administrator</td>
        <td>Administrators.</td>
    </tr>
</table>

### 3. OpenAPI Specification

OpenAPI specification in YAML format to describe the web application's web resources.
Link to the .yaml file in the group's repository.
Link to the Swagger generated documentation (e.g. https://app.swaggerhub.com/apis-docs/...).

The yaml code can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/blob/master/eap/openapi.yaml).

## A8: Vertical prototype

### 1. Implemented Features

#### 1.1. Implemented User Stories

#### 1.2. Implemented Web Resources

### 2. Prototype

---

## Revision history

No changes made after the first submission.

---

GROUP2135, DD/MM/YY

Alexandre Abreu, [up201800168@fe.up.pt](mailto:up201800168@fe.up.pt)

Rafael Cristino, [up201806680@fe.up.pt](mailto:up201806680@fe.up.pt)

Rui Pinto, [up201806441@fe.up.pt](mailto:up201806441@fe.up.pt)

Tiago Gomes, [up201806658@fe.up.pt](mailto:up201806658@fe.up.pt) (Editor)