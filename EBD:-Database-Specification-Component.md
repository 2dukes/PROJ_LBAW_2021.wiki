<!-- Project vision -->

TasteBuds helps people build a community of diverse, healthy and tasty eating habits.

## A4: Conceptual Data Model

This artefact contains the Conceptual Domain Model that will be used by the database. which is the UML class diagram for the relational database that depicts the relationships between the entities of the domain.

### 1. Class Diagram

![](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/wikis/images/ebd/class_diagram.jpg)

**Figure 29:** UML Class Diagram

---

## A5: Relational Schema, Validation and Schema Refinement

This artefact contains the Relational Schema which depicts the relations in the way they will be represented in the database, as well as its validation and refinement. Finally it also includes the SQL schema script.

### 1. Relational Schema

Relation schemas are described in the compact notation: 

Relation Reference  | Relation Compact Notation   
------------------- | ---------------------------------
R01                 | frequently_asked_question(<ins>id</ins>, question **NN**, answer **NN**)
R02                 | unit(<ins>id</ins>, name **NN**)
R03                 | conversion((<ins>unit_1</ins> **NN**, <ins>unit_2</ins> **NN**) &#x2192; unit, factor) 
R04                 | ingredient_recipe(<ins>id_recipe</ins> &#x2192; recipe, <ins>ingredient_id</ins> &#x2192; ingredient, unit_id &#x2192; unit, quantity **CK >= 0**)
R05                 | ingredient(<ins>id</ins>, name **NN**)
R06                 | tag(<ins>id</ins>, name **NN**)
R07                 | tag_recipe(<ins>id_tag</ins> &#x2192; tag, <ins>id_recipe</ins> &#x2192; recipe)
R08                 | category(<ins>id</ins>, name **NN**)
R09                 | step(<ins>id</ins>, name **NN**, description, id_recipe &#x2192; recipe)
R10                 | recipe(<ins>id</ins>, name **NN**, difficulty, description, servings **CK > 0**, preparation_time **CK >= 0**, cooking_time **CK >= 0**, additional_time **CK >= 0**, visibility **NN**, creation_time **DF NOW**, id_member &#x2192; member **NN**, id_category &#x2192; category, id_group &#x2192; group, score)
R11                 | favourite(<ins>id_recipe</ins> &#x2192; recipe, <ins>id_member</ins> &#x2192; member)
R12                 | group(<ins>id</ins>, name **NN**, description, visibility **NN**) 
R13                 | group_moderator(<ins>id_member</ins> &#x2192; member, <ins>id_group</ins> &#x2192; group)
R14                 | group_member(<ins>id_member</ins> &#x2192; member, <ins>id_group</ins> &#x2192; group)
R15                 | group_request(<ins>id_member</ins> &#x2192; member, <ins>id_group</ins> &#x2192; group, state **NN**, timestamp **DF NOW**)
R16                 | admin(<ins>id</ins>, email **UK NN**, password **NN**, name **NN**, username **UK NN**)
R17                 | member(<ins>id</ins>, email **UK NN**, password **NN**, name **NN**, username **UK NN**, city, bio, visibility **NN DF false**, is_banned **NN DF false**, country_id &#x2192; country, score)
R18                 | following((<ins>id_following</ins> **NN**, <ins>id_followed</ins> **NN**) &#x2192; member, state **NN**, timestamp **DF NOW**)
R19                 | country(<ins>id</ins>, abbreviation **NN**, name **NN**)
R20                 | message(<ins>id</ins>, text **NN**, read **NN DF false**, timestamp **DF NOW**, (id_receiver **NN**, id_sender **NN**) &#x2192; member)
R21                 | comment(<ins>id</ins>, text **NN**, rating **CK value >= 1 && value <= 5**, post_time **DF NOW**, id_member &#x2192; member **NN**, id_recipe &#x2192; recipe **NN**)
R22                 | answer((<ins>id_comment</ins>, father_comment **NN**) &#x2192; comment)
R23                 | comment_notification(<ins>id</ins>, read **NN DF false**, timestamp **DF NOW**, id_receiver &#x2192; member **NN**, id_comment &#x2192; comment **NN**)
R24                 | delete_notification(<ins>id</ins>, read **NN DF false**, timestamp **DF NOW**, id_receiver &#x2192; member **NN**, name_recipe **NN**)
R25                 | favourite_notification(<ins>id</ins>, read **NN DF false**, timestamp **DF NOW**, (id_receiver **NN**, id_caused_by **NN**) &#x2192; member, id_recipe &#x2192; recipe **NN**)
R26                 | comment_report(<ins>id</ins>, id_reporter &#x2192; member **NN**, reason **NN**, active **NN**, id_comment &#x2192; comment **NN**)
R27                 | recipe_report(<ins>id</ins>, id_reporter &#x2192; member **NN**, reason **NN**, active **NN**, id_recipe &#x2192; recipe **NN**)

where UK means UNIQUE KEY, NN means NOT NULL, DF means DEFAULT and CK means CHECK.


### 2. Domains

Specification of additional domains: 

Domain Name         | Domain Specification   
------------------- | ---------------------------------
NOW                 | DATE DEFAULT now()
Difficulty          | ENUM('easy','medium','hard','very hard')
State               | ENUM('pending','accepted','refused')

### 3. Schema Validation

Identification of all functional dependencies to achieve the normalization of all relation schemas. 

<table>
  <tr>
      <td colspan="2"><strong>Table R01 </strong>(frequently_asked_question)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0101</td>
      <td>{id} &#x2192; {question, answer}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R02 </strong>(unit)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0201</td>
      <td>{id} &#x2192; {name}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R03 </strong>(conversion)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {unit1, unit2}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0301</td>
      <td>{unit1, unit2} &#x2192; {factor}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R04 </strong>(ingredient_recipe)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_recipe, ingredient_id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0401</td>
      <td>{id_recipe, ingredient_id} &#x2192; {unit_id, quantity}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R05 </strong>(ingredient)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0501</td>
      <td>{id} &#x2192; {name}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R06 </strong>(tag)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0601</td>
      <td>{id} &#x2192; {name}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R07 </strong>(tag_recipe)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_tag, id_recipe}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td colspan="2">(none)</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R08 </strong>(category)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0801</td>
      <td>{id} &#x2192; {name}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R09 </strong>(step)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD0901</td>
      <td>{id} &#x2192; {name, description, id_recipe}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R10 </strong>(recipe)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1001</td>
      <td>{id} &#x2192; {name, difficulty, description, servings, preparation_time, cooking_time, additional_time, visibility, creation_time, id_member, id_category, id_group}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R11 </strong>(favourite)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_recipe, id_member}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1101</td>
      <td></td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R12 </strong>(group)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1201</td>
      <td>{id} &#x2192; {name, description, visibility}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R13 </strong>(group_moderator)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_member, id_group}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td colspan="2">(none)</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R14 </strong>(group_member)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_member, id_group}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td colspan="2">(none)</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R15 </strong>(group_request)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_member, id_group}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1501</td>
      <td>{id_member, id_group} &#x2192; {state, timestamp}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R16 </strong>(admin)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}, {username}, {email}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1601</td>
      <td>{id} &#x2192; {email, password, name, username}</td>
  </tr>
  <tr>
      <td>FD1602</td>
      <td>{username} &#x2192; {id, email, password, name}</td>
  </tr>
  <tr>
      <td>FD1603</td>
      <td>{email} &#x2192; {id, password, name, username}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R17 </strong>(member)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}, {username}, {email}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1701</td>
      <td>{id} &#x2192; {email, password, name, username, city, bio, visibility, is_banned, country_id}</td>
  </tr>
  <tr>
      <td>FD1702</td>
      <td>{username} &#x2192; {id, email, password, name, city, bio, visibility, is_banned, country_id}</td>
  </tr>
  <tr>
      <td>FD1703</td>
      <td>{email} &#x2192; {id, password, name, username, city, bio, visibility, is_banned, country_id}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R18 </strong>(following)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_following, id_followed}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1801</td>
      <td>{id_following, id_followed} &#x2192; {state, timestamp}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R19 </strong>(country)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD1901</td>
      <td>{id} &#x2192; {abbreviation, name}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R20 </strong>(message)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2001</td>
      <td>{id} &#x2192; {read, timestamp, id_receiver, id_sender}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R21 </strong>(comment)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2101</td>
      <td>{id} &#x2192; {text, rating, post_time, id_member, id_recipe}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R22 </strong>(answer)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id_comment}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2201</td>
      <td>{id_comment} &#x2192; {father_comment}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R23</strong> (comment_notification)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2301</td>
      <td>{id} &#x2192; {read, timestamp, id_receiver, id_comment}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R24 </strong>(delete_notification)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2401</td>
      <td>{id} &#x2192; {read, timestamp, id_receiver, name_recipe}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R25 </strong>(favourite_notification)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2501</td>
      <td>{id} &#x2192; {read, timestamp, id_receiver, id_caused_by, id_recipe}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R26 </strong>(comment_report)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2601</td>
      <td>{id} &#x2192; {id_reporter, reason, active, id_comment}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

<table>
  <tr>
      <td colspan="2"><strong>Table R27 </strong>(recipe_report)</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Keys: </strong> {id}</td>
  </tr>
  <tr>
      <td colspan="2"><strong>Functional Dependencies</strong></td>
  </tr>
  <tr>
      <td>FD2701</td>
      <td>{id} &#x2192; {comment_report, reason, active, id_recipe}</td>
  </tr>
  <tr>
      <td><strong>Normal Form</strong></td>
      <td>BCNF</td>
  </tr>
</table>

As all relations' normal form is the BCNF no changes were required and the schema's normal form is BCNF. 

### 4. SQL code
The SQL file can be consulted [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2135/-/blob/master/ebd/script.pgsql).
```sql
DROP SCHEMA IF EXISTS public CASCADE;
CREATE SCHEMA public;

CREATE DOMAIN "datetime" 
AS timestamp with time zone 
DEFAULT now()
NOT NULL;

CREATE TYPE Difficulty AS ENUM (
    'easy',
    'medium',
    'hard',
    'very hard'
);

CREATE TYPE State AS ENUM (
    'pending',
    'accepted',
    'rejected'
);

CREATE TABLE tb_group (
    id SERIAL,
    name text NOT NULL,
    description text NOT NULL,
    visibility boolean NOT NULL,

    CONSTRAINT group_PK PRIMARY KEY (id)
);

CREATE TABLE tb_country (
    id SERIAL,
    abbreviation text NOT NULL,
    name text NOT NULL,

    CONSTRAINT country_PK PRIMARY KEY (id)
);

CREATE TABLE tb_member (
    id SERIAL,
    email text UNIQUE NOT NULL,
    password text NOT NULL,
    name text NOT NULL,
    username text UNIQUE NOT NULL,
    city text,
    bio text,
    visibility boolean DEFAULT FALSE NOT NULL,
    is_banned boolean DEFAULT FALSE NOT NULL,
    id_country integer NOT NULL,
    score real,

    CONSTRAINT member_PK PRIMARY KEY (id),
    CONSTRAINT member_country_FK FOREIGN KEY (id_country) REFERENCES "tb_country" ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE tb_ingredient (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT ingredient_PK PRIMARY KEY (id)
);

CREATE TABLE tb_frequently_asked_question (
    id SERIAL,
    question text NOT NULL,
    answer text NOT NULL,

    CONSTRAINT frequently_asked_question_PK PRIMARY KEY (id)
);

CREATE TABLE tb_unit (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT unit_PK PRIMARY KEY (id)
);

CREATE TABLE tb_conversion (
    unit_1 integer NOT NULL,
    unit_2 integer NOT NULL,
    factor real NOT NULL,

    CONSTRAINT conversion_PK PRIMARY KEY (unit_1, unit_2),
    CONSTRAINT conversion_unit_1_FK FOREIGN KEY (unit_1) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT conversion_unit_2_FK FOREIGN KEY (unit_2) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_category (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT category_PK PRIMARY KEY (id)
);

CREATE TABLE tb_recipe (
    id SERIAL,
    name text NOT NULL,
    difficulty Difficulty NOT NULL,
    description text,
    servings integer,
    preparation_time integer,
    cooking_time integer,
    additional_time integer,
    visibility boolean NOT NULL,
    creation_time datetime NOT NULL,
    id_member integer NOT NULL,
    id_category integer,
    id_group integer,
    score real,

    CONSTRAINT recipe_PK PRIMARY KEY (id),
    CONSTRAINT recipe_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT recipe_category_FK FOREIGN KEY (id_category) REFERENCES "tb_category" (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT recipe_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT recipe_servings_CK CHECK (servings > 0),
    CONSTRAINT recipe_preparation_time_CK CHECK (preparation_time >= 0),
    CONSTRAINT recipe_cooking_time_CK CHECK (cooking_time >= 0),
    CONSTRAINT recipe_additional_time_CK CHECK (additional_time >= 0)
);

CREATE TABLE tb_ingredient_recipe (
    id_recipe integer NOT NULL,
    id_ingredient integer NOT NULL,
    id_unit integer NOT NULL,
    quantity real,

    CONSTRAINT ingredient_recipe_PK PRIMARY KEY (id_recipe, id_ingredient),
    CONSTRAINT ingredient_recipe_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_ingredient_FK FOREIGN KEY (id_ingredient) REFERENCES "tb_ingredient" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_unit_FK FOREIGN KEY (id_unit) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_non_negative_quantity_CK CHECK (quantity >= 0)
);

CREATE TABLE tb_tag (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT tag_PK PRIMARY KEY (id)
);

CREATE TABLE tb_tag_recipe (
    id_tag integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT tag_recipe_PK PRIMARY KEY (id_tag, id_recipe),
    CONSTRAINT tag_recipe_tag_FK FOREIGN KEY (id_tag) REFERENCES "tb_tag" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT tag_recipe_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_step (
    id SERIAL,
    name text NOT NULL,
    description text,
    id_recipe integer NOT NULL,

    CONSTRAINT step_PK PRIMARY KEY (id),
    CONSTRAINT step_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_favourite (
    id_recipe integer NOT NULL,
    id_member integer NOT NULL,

    CONSTRAINT favourite_PK PRIMARY KEY (id_recipe, id_member),
    CONSTRAINT favourite_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_moderator (
    id_member integer NOT NULL,
    id_group integer NOT NULL,

    CONSTRAINT group_moderator_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_moderator_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_moderator_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_member (
    id_member integer NOT NULL,
    id_group integer NOT NULL,

    CONSTRAINT group_member_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_member_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_member_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_request (
    id_member integer,
    id_group integer,
    state State NOT NULL,
    timestamp datetime,

    CONSTRAINT group_request_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_request_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_request_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_admin (
    id SERIAL,
    email text UNIQUE NOT NULL,
    password text NOT NULL,
    name text NOT NULL,
    username text UNIQUE NOT NULL,

    CONSTRAINT admin_PK PRIMARY KEY (id)
);

CREATE TABLE tb_following (
    id_following integer NOT NULL,
    id_followed integer NOT NULL,

    CONSTRAINT following_PK PRIMARY KEY (id_following, id_followed),
    CONSTRAINT following_following_FK FOREIGN KEY (id_following) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT following_followed_FK FOREIGN KEY (id_followed) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT following_diff_CK CHECK (id_following <> id_followed)
);

CREATE TABLE tb_message (
    id SERIAL,
    text text NOT NULL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    id_sender integer NOT NULL,

    CONSTRAINT message_PK PRIMARY KEY (id),
    CONSTRAINT message_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT message_sender_FK FOREIGN KEY (id_sender) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT message_not_same_user_CK CHECK (id_receiver <> id_sender)
);

CREATE TABLE tb_comment (
    id SERIAL,
    text text NOT NULL,
    rating integer,
    post_time datetime,
    id_member integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT comment_PK PRIMARY KEY (id),
    CONSTRAINT comment_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_rating_CK CHECK (rating IS NULL OR (rating >= 1 AND rating <= 5))
);

CREATE TABLE tb_answer (
    id_comment integer,
    father_comment integer NOT NULL,

    CONSTRAINT answer_PK PRIMARY KEY (id_comment),
    CONSTRAINT answer_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT answer_father_comment_FK FOREIGN KEY (father_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_comment_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    id_comment integer NOT NULL,

    CONSTRAINT comment_notification_PK PRIMARY KEY (id),
    CONSTRAINT comment_notification_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_notification_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_delete_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    name_recipe text NOT NULL,

    CONSTRAINT delete_notification_PK PRIMARY KEY (id),
    CONSTRAINT delete_notification_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_favourite_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    id_caused_by integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT favourite_notification_PK PRIMARY KEY (id),
    CONSTRAINT favourite_notification_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_notification_caused_by_FK FOREIGN KEY (id_caused_by) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_notification_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_notification_not_same_user_CK CHECK (id_receiver <> id_caused_by)
);

CREATE TABLE tb_comment_report (
    id SERIAL,
    id_reporter integer NOT NULL,
    reason text NOT NULL,
    active boolean NOT NULL,
    id_comment integer NOT NULL,

    CONSTRAINT comment_report_PK PRIMARY KEY (id),
    CONSTRAINT comment_report_reporter_FK FOREIGN KEY (id_reporter) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_report_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_recipe_report (
    id SERIAL,
    id_reporter integer NOT NULL,
    reason text NOT NULL,
    active boolean NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT recipe_report_PK PRIMARY KEY (id),
    CONSTRAINT recipe_report_reporter_FK FOREIGN KEY (id_reporter) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT recipe_report_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

```

---

## A6: Indexes, triggers, user functions, transactions and population

This artefact contains the physical schema of the database, tuple estimation, and the most frequent queries to be performed. Lastly, it includes all the SQL code necessary to define all data integrity constraints, indexes, transactions, and triggers.

### 1. Database Workload

In this section we predict the system load, mainly focusing on tuple estimation, frequent queries and frequent updates.

<!--  A study of the predicted system load (database load), organized in subsections.-->

#### 1.1. Tuple Estimation
    
| **Relation reference** | **Relation Name**         | **Order of magnitude** | **Estimated growth** |
| ---------------------- | ------------------------- | ---------------------- | -------------------- |
| R01                    | frequently_asked_question | tens                   | units per month      |
| R02                    | unit                      | units                  | units per month      |
| R03                    | conversion                | units                  | units per month      |
| R04                    | ingredient_recipe         | millions               | hundreds per month   |
| R05                    | ingredient                | thousands              | units per day        |
| R06                    | tag                       | hundreds               | tens per month       |
| R07                    | tag_recipe                | thousands              | thousands per day    |
| R08                    | category                  | units                  | units per year       |
| R09                    | step                      | tens of thousands      | thousands per day    |
| R10                    | recipe                    | thousands              | hundreds per day     |
| R11                    | favourite                 | millions               | thousands per day    |
| R12                    | group                     | hundreds               | tens per day         |
| R13                    | group_moderator           | hundreds               | tens per day         |
| R14                    | group_member              | thousands              | hundreds per day     |
| R15                    | group_request             | hundreds               | tens per day         |
| R16                    | admin                     | units                  | units per year       |
| R17                    | member                    | tens of thousands      | hundreds per day     |
| R18                    | following                 | tens of thousands      | hundreds per day     |
| R19                    | country                   | hundreds               | units per decade     |
| R20                    | message                   | millions               | thousands per day    |
| R21                    | comment                   | tens of thousands      | hundreds per day     |
| R22                    | answer                    | thousands              | tens per day         |
| R23                    | comment_notification      | tens of thousands      | thousands per day    |
| R24                    | delete_notification       | tens                   | units per month      |
| R25                    | favourite_notification    | millions               | thousands per day    |
| R26                    | comment_report            | hundreds               | units per day        |
| R27                    | recipe_report             | hundreds               | units per month      |

#### 1.2. Frequent Queries

<!-- Most important queries (SELECT) and their frequency. -->

<!--
TODO: add query to see if recipe is visible:
if the recipe is in a group:
    it is visible if the group is public or if the user is member of the group
else it is visible if the author is public 
else it is visible if the user follows the author
else is private
-->
<!--

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT0</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>One sentence describing the main goal</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td>magnitude per time</td>
  </tr>
</table>

```sql

```

---

-->

<!-- 4: Member Recipes - only selects the member's recipes that are not part of a group (those are only visible inside the group) -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT01</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get all of a member's recipes (that are not part of a group).</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- need to add visibility
SELECT tb_recipe.id, tb_recipe.name, tb_recipe.description, tb_recipe.servings, 
    tb_recipe.preparation_time, tb_recipe.cooking_time, tb_recipe.additional_time, 
    tb_recipe.visibility, tb_recipe.creation_time, 
    tb_category.name AS category, coalesce(tb_recipe.score, 0) as score
    -- , comment_elapsed_time(tb_recipe.creation_time) as elapsed_time  -- tried using this but was returning weird values :/

FROM tb_recipe JOIN tb_category ON tb_recipe.id_category = tb_category.id

WHERE id_member = $memberId AND id_group IS NULL;
```

---

<!--#### 20: Recipes of category-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT02</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get recipes of a given category.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_recipe.id
FROM tb_recipe
JOIN tb_category ON tb_recipe.id_category = tb_category.id
WHERE tb_category.id = $categoryId;
```

---

<!-- #### 24 - Get feed recipes -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT03</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get recipes to show in the member feed.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_recipe.id, tb_recipe.name as title, description, creation_time, tb_member.name as member_name, tb_recipe.score
FROM tb_recipe
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.visibility
AND tb_recipe.id_member IN (
	SELECT tb_following.id_followed AS id
	FROM tb_following
	JOIN tb_member ON tb_following.id_following = tb_member.id
	WHERE tb_member.id = $memberId
)
ORDER BY creation_time DESC
LIMIT 5;
```

---

<!--#### Filter by date-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT04</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Filter feed recipes by date.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- need to add visibility
SELECT tb_recipe.id, tb_recipe.name as title, description, creation_time, tb_member.name as member_name, tb_recipe.score
FROM tb_recipe
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.visibility AND creation_time > $lower_date_bound AND creation_time < $upper_date_bound
AND tb_recipe.id_member IN (
	SELECT tb_following.id_followed AS id
	FROM tb_following
	JOIN tb_member ON tb_following.id_following = tb_member.id
	WHERE tb_member.id = $memberId
)
ORDER BY creation_time DESC;
```

---

<!--#### Filter by difficulty-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT05</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Filter feed recipes by difficulty.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- need to add visibility
SELECT tb_recipe.id, tb_recipe.name as title, description, creation_time, tb_member.name as member_name, tb_recipe.score
FROM tb_recipe
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.visibility AND difficulty = $desired_difficulty
AND tb_recipe.id_member IN (
	SELECT tb_following.id_followed AS id
	FROM tb_following
	JOIN tb_member ON tb_following.id_following = tb_member.id
	WHERE tb_member.id = $memberId
)
ORDER BY creation_time DESC;
```

---

<!--#### Filter by rating-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT06</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Filter feed recipes by score.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- need to add visibility
SELECT tb_recipe.id, tb_recipe.name as title, description, creation_time, tb_member.name as member_name, tb_recipe.score
FROM tb_recipe
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.visibility AND score > $lower_score_bound AND score < $upper_score_bound
AND tb_recipe.id_member IN (
	SELECT tb_following.id_followed AS id
	FROM tb_following
	JOIN tb_member ON tb_following.id_following = tb_member.id
	WHERE tb_member.id = $memberId
)
ORDER BY creation_time DESC;
```

---

<!--#### 3 - Recipe information (tags, category, ingredients, units, steps, comments, etc.)-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT07</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's general information.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_recipe.name, tb_recipe.description, tb_recipe.servings, tb_recipe.preparation_time, tb_recipe.cooking_time, tb_recipe.additional_time,
    tb_recipe.creation_time, coalesce(tb_recipe.score, 0) AS score, tb_member.name AS member_name, tb_member.username AS member_username, tb_category.name AS category,
    (SELECT COUNT(*) FROM tb_comment WHERE id_recipe = $recipeId AND rating IS NOT NULL) AS number_ratings
FROM tb_recipe
JOIN tb_member ON tb_recipe.id_member = tb_member.id
JOIN tb_category ON tb_recipe.id_category = tb_category.id
WHERE (tb_recipe.id = $recipeId AND tb_recipe.visibility = TRUE) OR (tb_recipe.id = $recipeId AND tb_recipe.id_member = $userId); -- $recipeId | $userId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT08</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's tags.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Tags

SELECT tb_tag.id, tb_tag.name
FROM tb_tag_recipe
JOIN tb_recipe ON tb_tag_recipe.id_recipe = tb_recipe.id
JOIN tb_tag ON tb_tag_recipe.id_tag = tb_tag.id
WHERE tb_recipe.id = $recipeId; -- $recipeId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT09</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's ingredients.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Ingredients

SELECT tb_ingredient.id, tb_ingredient.name, tb_ingredient_recipe.quantity, tb_unit.name
FROM tb_ingredient_recipe
JOIN tb_recipe ON tb_ingredient_recipe.id_recipe = tb_recipe.id
JOIN tb_ingredient ON tb_ingredient_recipe.id_ingredient = tb_ingredient.id
JOIN tb_unit ON tb_ingredient_recipe.id_unit = tb_unit.id
WHERE tb_recipe.id = $recipeId; -- $recipeId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT10</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's steps.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Steps

SELECT tb_step.id, tb_step.name, tb_step.description
FROM tb_step
JOIN tb_recipe ON tb_step.id_recipe = tb_recipe.id
WHERE tb_recipe.id = $recipeId; -- $recipeId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT11</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's comments.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Comments

SELECT tb_comment.id, tb_comment.text, comment_elapsed_time(tb_comment.post_time), tb_answer.father_comment, tb_member.name, tb_member.id
FROM tb_comment
JOIN tb_answer ON tb_comment.id = tb_answer.id_comment
JOIN tb_member ON tb_comment.id_member = tb_member.id
WHERE tb_comment.id_recipe = $recipeId; -- $recipeId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT12</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given recipe's reviews.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td>magnitude per time</td>
  </tr>
</table>

```sql
-- Reviews

SELECT tb_comment.id, tb_comment.text, tb_comment.rating, comment_elapsed_time(tb_comment.post_time)
FROM tb_comment
JOIN tb_recipe ON tb_comment.id = tb_recipe.id
WHERE tb_comment.rating IS NOT NULL AND tb_recipe.id = $recipeId; -- $recipeId
```

---

<!--##### 6: Messages from two users-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT13</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get the messages exchanged between two given members.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT *
FROM tb_message
WHERE (id_receiver = $memberId1 AND id_sender = $memberId2) OR (id_receiver = $memberId2 AND id_sender = $memberId1)
ORDER BY timestamp DESC;
```

---

<!--#### 26 - Get comment notifications-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT14</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given member's recipes' comment notifications.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_comment_notification.id, read, tb_comment_notification.timestamp
FROM tb_comment_notification
JOIN tb_comment ON tb_comment_notification.id_comment = tb_comment.id
JOIN tb_recipe ON tb_comment.id_recipe = tb_recipe.id
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.id_member = $userId;
```

---

<!--#### 27 - Get delete notifications-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT15</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get the delete notifications (deletion of one of his recipes by an admin) of a given member.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_delete_notification.id, read, name_recipe, tb_delete_notification.timestamp
FROM tb_delete_notification
JOIN tb_member ON tb_delete_notification.id_receiver = tb_member.id
WHERE tb_delete_notification.id_receiver = $userId;
```

---

<!--#### 28 - Get favourite notifications-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT16</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get the favourite notifications of a given member.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_favourite_notification.id, read, tb_favourite_notification.timestamp, id_caused_by
FROM tb_favourite_notification
JOIN tb_recipe ON tb_favourite_notification.id_recipe = tb_recipe.id
JOIN tb_member ON tb_recipe.id_member = tb_member.id
WHERE tb_recipe.id_member = $userId;
```

---


<!-- #### 1 - Member Information (Profile) -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT17</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given member's profile information.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_member.name, tb_member.username, tb_member.city, tb_member.bio, coalesce(tb_member.score, 0) AS score, tb_country.name AS country,
(SELECT COUNT(*) FROM tb_recipe WHERE id_member = tb_member.id) AS number_recipes,
(SELECT COUNT(*) FROM tb_following WHERE id_following = tb_member.id) AS number_following,
(SELECT COUNT(*) FROM tb_following WHERE id_followed = tb_member.id) AS number_followed
FROM tb_member
JOIN tb_country ON tb_member.id_country = tb_country.id
WHERE tb_member.id = $userId OR tb_member.username = $username; -- $userId or $username
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT18</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get the members a given member follows.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>


```sql
-- Users following (Profile)

SELECT tb_following.id_followed 
FROM tb_following
WHERE tb_following.id_following = $userId; -- $userId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT19</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get the groups a given member is part of.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- User Groups (Profile)

SELECT tb_group.id, tb_group.name
FROM tb_group_member
JOIN tb_group ON tb_group_member.id_group = tb_group.id
WHERE tb_group_member.id_member = $userId; -- $userId
```

---

<!--#### 2 - Group Information -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT20</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given group's general information.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_group.name, tb_group.description
FROM tb_group
WHERE tb_group.id = $groupId; -- $groupId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT21</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given group's membership requests.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Group Requests

SELECT tb_group_request.state, tb_member.id, tb_member.name, tb_member.username
FROM tb_group_request
JOIN tb_member ON tb_group_request.id_member = tb_member.id
WHERE tb_group = $groupId; -- $groupId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT22</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given group's members.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Group Members

SELECT tb_group_member.id_member, tb_member.username
FROM tb_group_member
JOIN tb_member ON tb_group_member.id_member = tb_member.id
WHERE tb_group = $groupId; -- $groupId
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT23</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Get a given group's recipes.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT tb_recipe.id, tb_recipe.name, tb_recipe.description, tb_recipe.servings, 
    tb_recipe.preparation_time, tb_recipe.cooking_time, tb_recipe.additional_time, -- TODO: visibility
    tb_recipe.creation_time, 
    tb_category.name AS category, coalesce(tb_recipe.score, 0) as score
    -- , comment_elapsed_time(tb_recipe.creation_time) as elapsed_time  -- tried using this but was returning weird values :/

FROM tb_recipe JOIN tb_category ON tb_recipe.id_category = tb_category.id

WHERE id_group = $id_group;
```

---

<!-- #### 7 - Search [Recipes, Groups, Users, Categories] (FTS) -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT24</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Search recipes for a given query.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- Recipes
SELECT *, ts_rank(query_table._search, to_tsquery('simple', 'egg | beef')) AS "rank", _search
FROM    (SELECT tb_recipe.id AS recipe_id , tb_recipe.name AS recipe_name, tb_member.id AS member_id, tb_member.name AS member_name,
        tb_category.name AS category, string_agg(tb_tag.name, ' ') AS tag,
        (setweight(tb_recipe.search, 'A') ||
        setweight(tb_category.search, 'B') ||
        setweight(to_tsvector('english', string_agg(tb_tag.name, ' ')), 'B') ||
        setweight(tb_member.search, 'C')) AS _search
        FROM tb_recipe
        JOIN tb_member ON tb_recipe.id_member = tb_member.id
        JOIN tb_category ON tb_recipe.id_category = tb_category.id
        JOIN tb_tag_recipe ON tb_recipe.id = tb_tag_recipe.id_recipe
        JOIN tb_tag ON tb_tag_recipe.id_tag = tb_tag.id
        GROUP BY tb_recipe.id, tb_member.id, tb_category.name, tb_category.search
        ORDER BY tb_recipe.id) AS query_table
WHERE query_table._search @@ to_tsquery('simple', 'egg | beef')
ORDER BY "rank" DESC;
```

---

<!-- #### Category FTS query -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT25</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Search categories for a given query.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT *, ts_rank("search", to_tsquery('english', 'Desserts')) AS "rank"
FROM tb_category
WHERE "search" @@ to_tsquery('english', 'Desserts')
ORDER BY "rank" DESC;
```

---

<!--#### Member FTS query-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT26</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Search members for a given query.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT *, ts_rank("search", to_tsquery('simple', 'Mihai | Searle')) AS "rank"
FROM tb_member
WHERE "search" @@ to_tsquery('simple', 'Mihai | Searle')
ORDER BY "rank" DESC;
```

---

<!--#### Group FTS query-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>SELECT27</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Search groups for a given query.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
SELECT *, ts_rank("search", to_tsquery('english', 'Chef | Cook')) AS "rank"
FROM tb_group
WHERE "search" @@ to_tsquery('english', 'Chef | Cook')
ORDER BY "rank" DESC;
```



#### 1.3. Frequent Updates

<!-- Most important updates (INSERT, UPDATE, DELETE) and their frequency.-->


<!--

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE0</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>One sentence describing the main goal</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td>magnitude per time</td>
  </tr>
</table>

--->

<!--#### 15: Create recipe-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE01</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Insert new recipe.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_recipe (name, difficulty, description, servings, preparation_time, cooking_time, additional_time, visibility, creation_time, id_member, id_category)
VALUES ($title, $difficulty, $description, $servings, $preparation_time, $cooking_time, $additional_time, $visibility, $creation_time, $id_member, $id_category);
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE02</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Insert new recipe step.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_step (name, description, id_recipe) VALUES ($step_name, $step_description, $id_recipe);
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE03</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Insert new recipe tag.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_tag_recipe (id_tag, id_recipe) VALUES ($id_tag, $id_recipe);
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE04</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Insert new recipe ingredient.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_ingredient_recipe (id_recipe, id_ingredient, id_unit, quantity) VALUES ($id_recipe, $id_ingredient, $id_unit, $quantity);
```

---

<!--#### 13: Update recipe-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE05</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update a given recipe's general information.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_recipe
SET difficulty = $difficulty, description = $description, servings = $servings, preparation_time = $preparation_time, 
cooking_time = $cooking_time, additional_time = $additional_time, 
visibility = $visibility, id_category = $category
WHERE id = $recipeId;
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE06</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update a given recipe step.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_step   -- may need to update steps, may be repeated as necessary
SET name = $new_step_name, description = $new_step_description  
WHERE id = $id_step_to_update;
```

---

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE07</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update a given recipe's ingredient.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_ingredient_recipe  -- may need to update recipe ingredients, may be repeated as necessary
SET id_unit = $new_id_unit, quantity = $new_quantity
WHERE id_recipe = $id_recipe AND id_ingredient = $id_ingredient_to_update;
```

---

<!--#### 19: Delete recipe-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE08</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Delete a given recipe.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DELETE FROM tb_recipe WHERE id = $recipeId;   -- It should cascade to the steps, ingredient_recipes and comments
```

---


<!--#### 21 - Create review -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE09</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Create a review.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_comment(text, rating, id_member, id_recipe) 
VALUES($text, $rating, $id_member, $id_recipe);
```

---

<!--#### 22 - Create comment-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE10</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Create a comment.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
INSERT INTO tb_comment (text, id_member, id_recipe)
VALUES ($text, $id_member, $id_recipe);
```

---

<!--#### 23 - Delete comment -->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE11</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Delete a comment/review.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DELETE FROM tb_comment
WHERE id = $commentId;
```

---

<!--#### 25 - Send message-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE12</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Create a private message.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
-- User A sends a message to the user B
INSERT INTO tb_message (text, id_receiver, id_sender)
    VALUES ($text, $id_user_b, $id_user_a);
```

---

<!--#### 29 - Update comment notification status-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE13</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update comment notification read status.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_comment_notification
SET read = TRUE
WHERE id = $idCommentNotification;
```

---

<!--#### 30 - Update delete notification status-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE14</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update delete notification read status.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_delete_notification
SET read = TRUE
WHERE id = $idDeleteNotification;
```

---

<!--#### 31 - Update delete notification status-->

<table>
  <tr>
      <td><strong>Query</strong></td>
      <td><strong>UPDATE15</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>Update favourite notification read status.</td>
  </tr>
  <tr>
      <td><strong>Frequency</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
UPDATE tb_favourite_notification
SET read = TRUE
WHERE id = $idFavouriteNotification;
```

### 2. Proposed Indices

#### 2.1. Performance Indices

<!-- Indices proposed to improve performance of the identified queries. 

<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX0</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

-->

<!--#### Index id_member - tb_recipe (3, 26)-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX01</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT01, SELECT03, SELECT04, SELECT05, SElECT06,  SELECT07</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_member</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS member_recipe_index;
CREATE INDEX member_recipe_index ON tb_recipe USING hash(id_member);
```

---

<!--#### Index id_category - tb_recipe (3)-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX02</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT02, SELECT07</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_category</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS category_recipe_index;
CREATE INDEX category_recipe_index ON tb_recipe USING hash(id_category);
```

---

<!--#### Index id_group - tb_recipe (3)-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX03</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT23</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_group</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS group_recipe_index;
CREATE INDEX group_recipe_index ON tb_recipe USING hash(id_group);
```

---

<!--#### Index (id_sender, id_receiver) - tb_message (3)-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX04</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT13</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_message</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>(id_sender, id_receiver)</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS message_index;
CREATE INDEX message_index ON tb_message USING hash(id_sender, id_receiver);
```

---

<!--#### Index rating - tb_recipe-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX05</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT06</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>score</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>B-tree</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS rating_index;
CREATE INDEX rating_index ON tb_recipe USING (score); -- B-tree by default
```

---

<!-- #### Index id_member - tb_comment-->
*Is this one really necessary?*
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX06</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_comment</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_member</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS member_comment_index;
CREATE INDEX member_comment_index ON tb_comment USING hash(id_member);
```

---

<!--#### Index id_recipe - tb_comment-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX07</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT11</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_comment</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_recipe</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS recipe_comment_index;
CREATE INDEX recipe_comment_index ON tb_comment USING hash(id_recipe);
```

---

<!-- #### Index id_receiver - tb_delete_notification -->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX08</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT15</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_delete_notification</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>id_receiver</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS receiver_delete_notification_index;
CREATE INDEX receiver_delete_notification_index ON tb_delete_notification USING hash(id_receiver);
```

---

<!-- #### Index creation_time - tb_recipe -->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX09</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT04</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>creation_time</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>B-tree></td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS recipe_creation_time_index;
CREATE INDEX recipe_creation_time_index ON tb_recipe USING (creation_time);
```

---

<!--#### Index difficulty - tb_recipe-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX10</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT05</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>difficulty</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS recipe_difficulty_index;
CREATE INDEX recipe_difficulty_index ON tb_recipe USING hash(difficulty);
```

---

<!--#### Index username - tb_member-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX11</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT17</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_member</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>username</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>Hash</td>
  </tr>
  <tr>
      <td><strong>Cardinality</strong></td>
      <td><i>TODO</i></td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
DROP INDEX IF EXISTS member_username_index;
CREATE INDEX member_username_index ON tb_member USING hash(username);
```


#### 2.2. Full-text Search Indices

<!-- The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details. -->


<!--##### FTS index in category -->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX12</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT25</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_category</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>search</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>GIN</td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
ALTER TABLE tb_category
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS categories_fts;
CREATE INDEX categories_fts ON tb_category USING GIN(search);
```

---

<!--##### FTS Index in member-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX13</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT26</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_member</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>search</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>GIN</td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
ALTER TABLE tb_member
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS users_fts;
CREATE INDEX users_fts ON tb_member USING GIN(search);
```

---

<!--##### FTS index in recipe-->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX14</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT24</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_recipe</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>search</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>GIN</td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
ALTER TABLE tb_recipe
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS recipes_fts;
CREATE INDEX recipes_fts ON tb_recipe USING GIN(search);
```

---

<!-- ##### FTS index in group -->
<table>
  <tr>
      <td><strong>Index</strong></td>
      <td><strong>IDX15</strong></td>
  </tr>
  <tr>
      <td><strong>Related Queries</strong></td>
      <td>SELECT27</td>
  </tr>
  <tr>
      <td><strong>Relation</strong></td>
      <td>tb_group</td>
  </tr>
  <tr>
      <td><strong>Attribute</strong></td>
      <td>search</td>
  </tr>
  <tr>
      <td><strong>Type</strong></td>
      <td>GIN</td>
  </tr>
  <tr>
      <td><strong>Clustering</strong></td>
      <td>No</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td><i>TODO</i></td>
  </tr>
</table>

```sql
ALTER TABLE tb_group
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS groups_fts;
CREATE INDEX groups_fts ON tb_group USING GIN(search);
```

---

### 3. Triggers and User-defined Functions

<!--User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values. -->

<!--

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code` |  |

<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER0</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td></td>
  </tr>
</table>
-->


<!--#### User defined function for calculating comment elapsed time (should this go in triggers/udf section?)-->
<table>
  <tr>
      <td><strong>User-defined Function</strong></td>
      <td><strong>UDF01 (???)</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This user-defined function outputs human-friendly text with the elapsed time since the given 'timestamptz'.</td>
  </tr>
</table>

```sql
DROP FUNCTION IF EXISTS comment_elapsed_time(timestamptz) CASCADE;
CREATE OR REPLACE FUNCTION comment_elapsed_time(comment_creation_time timestamptz)
RETURNS TEXT AS $timeString$ 
DECLARE 
    time_unit INTEGER;
BEGIN
    -- Year
	SELECT EXTRACT(YEAR FROM AGE(now(), comment_creation_time)) INTO time_unit;
   	IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' years ago');
        ELSE
            RETURN CONCAT(time_unit, ' year ago');
        END IF;
    END IF;
    
    -- Months
	SELECT EXTRACT(MONTH FROM AGE(now(), comment_creation_time)) INTO time_unit;
	IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' months ago');
        ELSE
            RETURN CONCAT(time_unit, ' month ago');
        END IF;
    END IF;

    -- Days
	SELECT EXTRACT(DAY FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' days ago');
        ELSE
            RETURN CONCAT(time_unit, ' day ago');
        END IF;
    END IF;

    -- Hours
	SELECT EXTRACT(HOUR FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' hours ago');
        ELSE
            RETURN CONCAT(time_unit, ' hour ago');
        END IF;
    END IF;

    -- Minutes
	SELECT EXTRACT(MINUTE FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' minutes ago');
        ELSE
            RETURN CONCAT(time_unit, ' minute ago');
        END IF;
    END IF;

    -- Seconds
	SELECT EXTRACT(SECOND FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' seconds ago');
        ELSE
            RETURN CONCAT(time_unit, ' second ago');
        END IF;
    END IF;

    RETURN time_unit;
END;
$timeString$ LANGUAGE plpgsql;
```

---

<!--#### An user can only rate a recipe once-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER01</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>An user can only rate a recipe once. This trigger raises an exception is that rule is being broken by the update or insertion of a comment or review.</td>
  </tr>
</table>

```sql
CREATE OR REPLACE FUNCTION single_rating() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.rating IS NOT NULL AND EXISTS (
            SELECT FROM tb_comment 
            WHERE id_recipe = NEW.id_recipe 
                AND id_member = NEW.id_member 
                AND rating IS NOT NULL 
                AND id != NEW.id   -- the id may be equal in case of update
    ) THEN
        RAISE EXCEPTION 'A user can only rate a recipe once.';
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS single_rating_tg ON tb_comment;
CREATE TRIGGER single_rating_tg
BEFORE INSERT OR UPDATE ON tb_comment
FOR EACH ROW
EXECUTE PROCEDURE single_rating();
```

---

<!--#### The date of a review/comment/answer must be after the post's creation date-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER02</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>The date of a comment or review must be after the post's creation date. This trigger raises an exception if that rule is being broken by the update or insertion of a comment or review.</td>
  </tr>
</table>

```sql
CREATE OR REPLACE FUNCTION comment_date_precedence() RETURNS TRIGGER AS $$
DECLARE
    recipe_time timestamptz := (SELECT creation_time FROM tb_recipe WHERE id = NEW.id_recipe);
BEGIN
    IF NEW.post_time IS NOT NULL AND NEW.post_time < recipe_time THEN
        RAISE EXCEPTION 'The date/time of a comment/review must be after the recipe''s creation date. Comment id = (%)', NEW.id;
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS comment_date_precedence_tg ON tb_comment;
CREATE TRIGGER comment_date_precedence_tg
BEFORE INSERT OR UPDATE ON tb_comment
FOR EACH ROW
EXECUTE PROCEDURE comment_date_precedence();
```

---


<!--#### The date of an answer must be after the comment's creation date-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER03</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>The date of an answer must be after the comment's creation date. This trigger raises an exception if that rule is being broken by the update or insertion of an answer.</td>
  </tr>
</table>

```sql
CREATE OR REPLACE FUNCTION answer_date_precedence() RETURNS TRIGGER AS $$
DECLARE
    original_comment_time timestamptz := (SELECT post_time FROM tb_comment WHERE id = NEW.father_comment);
    answer_time timestamptz := (SELECT post_time FROM tb_comment WHERE id = NEW.id_comment);
BEGIN
    IF answer_time < original_comment_time THEN
        RAISE EXCEPTION 'The date/time of an answer must be after the original comment''s creation date. Comment id = (%), answer id = (%)', NEW.father_comment, NEW.id_comment;
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS answer_date_precedence_tg ON tb_answer;
CREATE TRIGGER answer_date_precedence_tg
BEFORE INSERT OR UPDATE ON tb_answer
FOR EACH ROW
EXECUTE PROCEDURE answer_date_precedence();
```

---

<!--#### The default value for the following state depends on the member's visibility-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER04</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>The default value for the following state depends on the member's visibility. This trigger modifies the value of the 'state' field of an insertion to enforce that.</td>
  </tr>
</table>

```sql
CREATE OR REPLACE FUNCTION default_following_state() RETURNS TRIGGER AS $$
DECLARE
    member_visibility boolean := (SELECT visibility FROM tb_member WHERE id = NEW.id_followed);
BEGIN
    IF NEW.state IS NULL THEN
        IF member_visibility = TRUE THEN  -- if the member's profile is public
            NEW.state := 'accepted';
        ELSE
            NEW.state := 'pending';
        END IF; 
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS default_following_state_tg ON tb_following;
CREATE TRIGGER default_following_state_tg
BEFORE INSERT ON tb_following
FOR EACH ROW
EXECUTE PROCEDURE default_following_state();
```

---


<!--#### Name search FTS Trigger-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER05 (? procedure)</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This trigger procedure makes sure that the field 'search', which is a 'ts_vector', of the new row is up to date.</td>
  </tr>
</table>

```sql
CREATE FUNCTION name_search() RETURNS TRIGGER AS $$
DECLARE
    idiom regconfig := TG_ARGV[0];
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.search = to_tsvector(idiom, NEW.name);
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF NEW.name <> OLD.name THEN   
            NEW.search = to_tsvector(idiom, NEW.name);
        END IF;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;
```

---


<!--#### Category FTS Trigger-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER06</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This trigger executes the TRIGGER05 procedure to an insertion or update on 'tb_category'.</td>
  </tr>
</table>

```sql
DROP TRIGGER IF EXISTS category_search_tg ON tb_category;
CREATE TRIGGER category_search_tg
BEFORE INSERT OR UPDATE ON tb_category
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');
```

---

<!--#### Member FTS trigger-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER07</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This trigger executes the TRIGGER05 procedure to an insertion or update on 'tb_member'.</td>
  </tr>
</table>

```sql
DROP TRIGGER IF EXISTS users_search_tg ON tb_member;
CREATE TRIGGER users_search_tg
BEFORE INSERT OR UPDATE ON tb_member
FOR EACH ROW
EXECUTE PROCEDURE name_search('simple');
```

---

<!--#### Recipe FTS Trigger-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER08</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This trigger executes the TRIGGER05 procedure to an insertion or update on 'tb_recipe'.</td>
  </tr>
</table>

```sql
DROP TRIGGER IF EXISTS recipes_search_tg ON tb_recipe;
CREATE TRIGGER recipes_search_tg
BEFORE INSERT OR UPDATE ON tb_recipe
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');
```

---

<!--#### Group FTS Trigger-->
<table>
  <tr>
      <td><strong>Trigger</strong></td>
      <td><strong>TRIGGER09</strong></td>
  </tr>
  <tr>
      <td><strong>Description</strong></td>
      <td>This trigger executes the TRIGGER05 procedure to an insertion or update on 'tb_group'.</td>
  </tr>
</table>

```sql
DROP TRIGGER IF EXISTS groups_search_tg ON tb_group;
CREATE TRIGGER groups_search_tg
BEFORE INSERT OR UPDATE ON tb_group
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');
```

### 4. Transactions

<!--

| SQL Reference | Transaction Name |
|---------------|------------------|
| Justification | Justification for the transaction. |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code` |  |

<table>
  <tr>
      <td><strong>T0</strong></td>
      <td></td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td></td>
  </tr>
  <tr>
      <td><strong>Isolation Level</strong></td>
      <td></td>
  </tr>
</table>

-->

<!--#### Create recipe transaction-->
<table>
  <tr>
      <td><strong>T01</strong></td>
      <td>Create recipe</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td>The recipe creation should be all or nothing, as we cannot have the recipe's steps, tags or ingredients being partially inserted. In this case, the isolation level doesn't have much importance, because we are only inserting.</td>
  </tr>
  <tr>
      <td><strong>Isolation Level</strong></td>
      <td>Read commited</td>
  </tr>
</table>

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITED;
BEGIN TRANSACTION;

INSERT INTO tb_recipe (name, difficulty, description, servings, preparation_time, cooking_time, additional_time, visibility, creation_time, id_member, id_category)
VALUES ($title, $difficulty, $description, $servings, $preparation_time, $cooking_time, $additional_time, $visibility, $creation_time, $id_member, $id_category);

INSERT INTO tb_step (name, description, id_recipe) VALUES ($step_name, $step_description, $id_recipe);  -- this tag is repeated for each step

INSERT INTO tb_tag_recipe (id_tag, id_recipe) VALUES ($id_tag, $id_recipe);  -- this line is repeated for each tag

INSERT INTO tb_ingredient_recipe (id_recipe, id_ingredient, id_unit, quantity) VALUES ($id_recipe, $id_ingredient, $id_unit, $quantity); -- this line is repeated for each ingredient

COMMIT;
```

---

<!--#### Reply to comment transaction-->
<table>
  <tr>
      <td><strong>T02</strong></td>
      <td>Reply to comment</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td>The answer insertion must be all or nothing, because we don't want to insert the new comment (which the answer) and then not have it linked with its parent, which would result in it being treated as if it was a regular comment. In this case, the isolation level doesn't have much importance, because we are only inserting.</td>
  </tr>
  <tr>
      <td><strong>Isolation Level</strong></td>
      <td>Read committed</td>
  </tr>
</table>

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITED;
BEGIN TRANSACTION;

WITH new_comment AS (
    INSERT INTO tb_comment (text, rating, id_member, id_recipe) 
        VALUES ($text, NULL, $id_member, $id_recipe) RETURNING id AS new_comment_id
)
INSERT INTO tb_answer (id_comment, father_comment) SELECT new_comment_id AS id_comment, $father_comment as father_comment FROM new_comment;

COMMIT;
```

---

<!--#### Update recipe transaction-->
<table>
  <tr>
      <td><strong>T03</strong></td>
      <td>Update recipe</td>
  </tr>
  <tr>
      <td><strong>Justification</strong></td>
      <td>Updating a recipe must be an all or nothing operation because we don't want to have the recipe be partially altered, which would render it totally invalid. In this case, the isolation level doesn't have much importance, because we are only inserting.</td>
  </tr>
  <tr>
      <td><strong>Isolation Level</strong></td>
      <td>Read committed</td>
  </tr>
</table>

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITED;
BEGIN TRANSACTION;

UPDATE tb_recipe
SET difficulty = $difficulty, description = $description, servings = $servings, preparation_time = $preparation_time, 
cooking_time = $cooking_time, additional_time = $additional_time, 
visibility = $visibility, id_category = $category
WHERE id = $id_recipe;

INSERT INTO tb_step (name, description, id_recipe) VALUES ($step_name, $step_description, $id_recipe);  -- may need to add steps, may be repeated as necessary

UPDATE tb_step   -- may need to update steps, may be repeated as necessary
SET name = $new_step_name, description = $new_step_description  
WHERE id = $id_step_to_update;

DELETE FROM tb_step WHERE id = $id_step_to_delete; -- may need to delete steps, may be repeated as necessary

INSERT INTO tb_tag_recipe (id_tag, id_recipe) VALUES ($id_tag, $id_recipe);  -- may need to add tags, may be repeated as necessary

DELETE FROM tb_tag_recipe WHERE id_tag = $id_tag_to_delete AND id_recipe = $id_recipe;  -- may need to remove tags, may be repeated as necessary

INSERT INTO tb_ingredient_recipe (id_recipe, id_ingredient, id_unit, quantity) VALUES ($id_recipe, $id_ingredient, $id_unit, $quantity); -- may need to add ingredients, may be repeated as necessary

UPDATE tb_ingredient_recipe  -- may need to update recipe ingredients, may be repeated as necessary
SET id_unit = $new_id_unit, quantity = $new_quantity
WHERE id_recipe = $id_recipe AND id_ingredient = $id_ingredient_to_update;

DELETE FROM tb_ingredient_recipe WHERE id_recipe = $id_recipe AND id_ingredient = $id_ingredient_to_delete;   -- may need to delete ingredients, may be repeated as necessary

COMMIT;
```

### 5. Complete SQL Code
#### 5.1. Database schema

```sql
DROP SCHEMA IF EXISTS public CASCADE;
CREATE SCHEMA public;

CREATE DOMAIN "datetime" 
AS timestamp with time zone 
DEFAULT now()
NOT NULL;

CREATE TYPE Difficulty AS ENUM (
    'easy',
    'medium',
    'hard',
    'very hard'
);

CREATE TYPE State AS ENUM (
    'pending',
    'accepted',
    'rejected'
);

CREATE TABLE tb_group (
    id SERIAL,
    name text NOT NULL,
    description text NOT NULL,
    visibility boolean NOT NULL,

    CONSTRAINT group_PK PRIMARY KEY (id)
);

CREATE TABLE tb_country (
    id SERIAL,
    abbreviation text NOT NULL,
    name text NOT NULL,

    CONSTRAINT country_PK PRIMARY KEY (id)
);

CREATE TABLE tb_member (
    id SERIAL,
    email text UNIQUE NOT NULL,
    password text NOT NULL,
    name text NOT NULL,
    username text UNIQUE NOT NULL,
    city text,
    bio text,
    visibility boolean DEFAULT FALSE NOT NULL,
    is_banned boolean DEFAULT FALSE NOT NULL,
    id_country integer NOT NULL,
    score real,

    CONSTRAINT member_PK PRIMARY KEY (id),
    CONSTRAINT member_country_FK FOREIGN KEY (id_country) REFERENCES "tb_country" ON DELETE SET NULL ON UPDATE CASCADE
);

CREATE TABLE tb_ingredient (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT ingredient_PK PRIMARY KEY (id)
);

CREATE TABLE tb_frequently_asked_question (
    id SERIAL,
    question text NOT NULL,
    answer text NOT NULL,

    CONSTRAINT frequently_asked_question_PK PRIMARY KEY (id)
);

CREATE TABLE tb_unit (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT unit_PK PRIMARY KEY (id)
);

CREATE TABLE tb_conversion (
    unit_1 integer NOT NULL,
    unit_2 integer NOT NULL,
    factor real NOT NULL,

    CONSTRAINT conversion_PK PRIMARY KEY (unit_1, unit_2),
    CONSTRAINT conversion_unit_1_FK FOREIGN KEY (unit_1) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT conversion_unit_2_FK FOREIGN KEY (unit_2) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_category (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT category_PK PRIMARY KEY (id)
);

CREATE TABLE tb_recipe (
    id SERIAL,
    name text NOT NULL,
    difficulty Difficulty NOT NULL,
    description text,
    servings integer,
    preparation_time integer,
    cooking_time integer,
    additional_time integer,
    creation_time datetime NOT NULL,
    id_member integer NOT NULL,
    id_category integer,
    id_group integer,
    score real,

    CONSTRAINT recipe_PK PRIMARY KEY (id),
    CONSTRAINT recipe_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT recipe_category_FK FOREIGN KEY (id_category) REFERENCES "tb_category" (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT recipe_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT recipe_servings_CK CHECK (servings > 0),
    CONSTRAINT recipe_preparation_time_CK CHECK (preparation_time >= 0),
    CONSTRAINT recipe_cooking_time_CK CHECK (cooking_time >= 0),
    CONSTRAINT recipe_additional_time_CK CHECK (additional_time >= 0)
);

CREATE TABLE tb_ingredient_recipe (
    id_recipe integer NOT NULL,
    id_ingredient integer NOT NULL,
    id_unit integer NOT NULL,
    quantity real,

    CONSTRAINT ingredient_recipe_PK PRIMARY KEY (id_recipe, id_ingredient),
    CONSTRAINT ingredient_recipe_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_ingredient_FK FOREIGN KEY (id_ingredient) REFERENCES "tb_ingredient" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_unit_FK FOREIGN KEY (id_unit) REFERENCES "tb_unit" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ingredient_recipe_non_negative_quantity_CK CHECK (quantity >= 0)
);

CREATE TABLE tb_tag (
    id SERIAL,
    name text NOT NULL,

    CONSTRAINT tag_PK PRIMARY KEY (id)
);

CREATE TABLE tb_tag_recipe (
    id_tag integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT tag_recipe_PK PRIMARY KEY (id_tag, id_recipe),
    CONSTRAINT tag_recipe_tag_FK FOREIGN KEY (id_tag) REFERENCES "tb_tag" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT tag_recipe_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_step (
    id SERIAL,
    name text NOT NULL,
    description text,
    id_recipe integer NOT NULL,

    CONSTRAINT step_PK PRIMARY KEY (id),
    CONSTRAINT step_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_favourite (
    id_recipe integer NOT NULL,
    id_member integer NOT NULL,

    CONSTRAINT favourite_PK PRIMARY KEY (id_recipe, id_member),
    CONSTRAINT favourite_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_moderator (
    id_member integer NOT NULL,
    id_group integer NOT NULL,

    CONSTRAINT group_moderator_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_moderator_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_moderator_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_member (
    id_member integer NOT NULL,
    id_group integer NOT NULL,

    CONSTRAINT group_member_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_member_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_member_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_group_request (
    id_member integer,
    id_group integer,
    state State NOT NULL,
    timestamp datetime,

    CONSTRAINT group_request_PK PRIMARY KEY (id_member, id_group),
    CONSTRAINT group_request_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT group_request_group_FK FOREIGN KEY (id_group) REFERENCES "tb_group" ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_admin (
    id SERIAL,
    email text UNIQUE NOT NULL,
    password text NOT NULL,
    name text NOT NULL,
    username text UNIQUE NOT NULL,

    CONSTRAINT admin_PK PRIMARY KEY (id)
);

CREATE TABLE tb_following (
    id_following integer NOT NULL,
    id_followed integer NOT NULL,
    state State NOT NULL,
    timestamp datetime, 

    CONSTRAINT following_PK PRIMARY KEY (id_following, id_followed),
    CONSTRAINT following_following_FK FOREIGN KEY (id_following) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT following_followed_FK FOREIGN KEY (id_followed) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT following_diff_CK CHECK (id_following <> id_followed)
);

CREATE TABLE tb_message (
    id SERIAL,
    text text NOT NULL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    id_sender integer NOT NULL,

    CONSTRAINT message_PK PRIMARY KEY (id),
    CONSTRAINT message_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT message_sender_FK FOREIGN KEY (id_sender) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT message_not_same_user_CK CHECK (id_receiver <> id_sender)
);

CREATE TABLE tb_comment (
    id SERIAL,
    text text NOT NULL,
    rating integer,
    post_time datetime,
    id_member integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT comment_PK PRIMARY KEY (id),
    CONSTRAINT comment_member_FK FOREIGN KEY (id_member) REFERENCES "tb_member" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_rating_CK CHECK (rating IS NULL OR (rating >= 1 AND rating <= 5))
);

CREATE TABLE tb_answer (
    id_comment integer,
    father_comment integer NOT NULL,

    CONSTRAINT answer_PK PRIMARY KEY (id_comment),
    CONSTRAINT answer_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT answer_father_comment_FK FOREIGN KEY (father_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_comment_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_comment integer NOT NULL,

    CONSTRAINT comment_notification_PK PRIMARY KEY (id),
    CONSTRAINT comment_notification_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_delete_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_receiver integer NOT NULL,
    name_recipe text NOT NULL,

    CONSTRAINT delete_notification_PK PRIMARY KEY (id),
    CONSTRAINT delete_notification_receiver_FK FOREIGN KEY (id_receiver) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_favourite_notification (
    id SERIAL,
    read boolean DEFAULT FALSE NOT NULL,
    timestamp datetime,
    id_caused_by integer NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT favourite_notification_PK PRIMARY KEY (id),
    CONSTRAINT favourite_notification_caused_by_FK FOREIGN KEY (id_caused_by) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT favourite_notification_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_comment_report (
    id SERIAL,
    id_reporter integer NOT NULL,
    reason text NOT NULL,
    active boolean NOT NULL,
    id_comment integer NOT NULL,

    CONSTRAINT comment_report_PK PRIMARY KEY (id),
    CONSTRAINT comment_report_reporter_FK FOREIGN KEY (id_reporter) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT comment_report_comment_FK FOREIGN KEY (id_comment) REFERENCES "tb_comment" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE tb_recipe_report (
    id SERIAL,
    id_reporter integer NOT NULL,
    reason text NOT NULL,
    active boolean NOT NULL,
    id_recipe integer NOT NULL,

    CONSTRAINT recipe_report_PK PRIMARY KEY (id),
    CONSTRAINT recipe_report_reporter_FK FOREIGN KEY (id_reporter) REFERENCES "tb_member" (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT recipe_report_recipe_FK FOREIGN KEY (id_recipe) REFERENCES "tb_recipe" (id) ON DELETE CASCADE ON UPDATE CASCADE
);

-- INDEXES


DROP INDEX IF EXISTS member_recipe_index;
CREATE INDEX member_recipe_index ON tb_recipe USING hash(id_member);


DROP INDEX IF EXISTS category_recipe_index;
CREATE INDEX category_recipe_index ON tb_recipe USING hash(id_category);


DROP INDEX IF EXISTS group_recipe_index;
CREATE INDEX group_recipe_index ON tb_recipe USING hash(id_group);


DROP INDEX IF EXISTS message_index;
CREATE INDEX message_index ON tb_message USING hash(id_sender, id_receiver);


DROP INDEX IF EXISTS rating_index;
CREATE INDEX rating_index ON tb_recipe USING (score); -- B-tree by default


DROP INDEX IF EXISTS member_comment_index;
CREATE INDEX member_comment_index ON tb_comment USING hash(id_member);


DROP INDEX IF EXISTS recipe_comment_index;
CREATE INDEX recipe_comment_index ON tb_comment USING hash(id_recipe);


DROP INDEX IF EXISTS receiver_delete_notification_index;
CREATE INDEX receiver_delete_notification_index ON tb_delete_notification USING hash(id_receiver);


DROP INDEX IF EXISTS recipe_creation_time_index;
CREATE INDEX recipe_creation_time_index ON tb_recipe USING (creation_time);


DROP INDEX IF EXISTS recipe_difficulty_index;
CREATE INDEX recipe_difficulty_index ON tb_recipe USING hash(difficulty);


DROP INDEX IF EXISTS member_username_index;
CREATE INDEX member_username_index ON tb_member USING hash(username);


ALTER TABLE tb_category
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS categories_fts;
CREATE INDEX categories_fts ON tb_category USING GIN(search);


ALTER TABLE tb_member
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS users_fts;
CREATE INDEX users_fts ON tb_member USING GIN(search);


ALTER TABLE tb_recipe
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS recipes_fts;
CREATE INDEX recipes_fts ON tb_recipe USING GIN(search);


ALTER TABLE tb_group
ADD COLUMN search tsvector;

DROP INDEX IF EXISTS groups_fts;
CREATE INDEX groups_fts ON tb_group USING GIN(search);


-- TRIGGERS

DROP FUNCTION IF EXISTS comment_elapsed_time(timestamptz) CASCADE;
CREATE OR REPLACE FUNCTION comment_elapsed_time(comment_creation_time timestamptz)
RETURNS TEXT AS $timeString$ 
DECLARE 
    time_unit INTEGER;
BEGIN
    -- Year
	SELECT EXTRACT(YEAR FROM AGE(now(), comment_creation_time)) INTO time_unit;
   	IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' years ago');
        ELSE
            RETURN CONCAT(time_unit, ' year ago');
        END IF;
    END IF;
    
    -- Months
	SELECT EXTRACT(MONTH FROM AGE(now(), comment_creation_time)) INTO time_unit;
	IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' months ago');
        ELSE
            RETURN CONCAT(time_unit, ' month ago');
        END IF;
    END IF;

    -- Days
	SELECT EXTRACT(DAY FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' days ago');
        ELSE
            RETURN CONCAT(time_unit, ' day ago');
        END IF;
    END IF;

    -- Hours
	SELECT EXTRACT(HOUR FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' hours ago');
        ELSE
            RETURN CONCAT(time_unit, ' hour ago');
        END IF;
    END IF;

    -- Minutes
	SELECT EXTRACT(MINUTE FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' minutes ago');
        ELSE
            RETURN CONCAT(time_unit, ' minute ago');
        END IF;
    END IF;

    -- Seconds
	SELECT EXTRACT(SECOND FROM AGE(now(), comment_creation_time)) INTO time_unit;
    IF time_unit > 0 THEN
        IF time_unit > 1 THEN
            RETURN CONCAT(time_unit, ' seconds ago');
        ELSE
            RETURN CONCAT(time_unit, ' second ago');
        END IF;
    END IF;

    RETURN time_unit;
END;
$timeString$ LANGUAGE plpgsql;


CREATE OR REPLACE FUNCTION single_rating() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.rating IS NOT NULL AND EXISTS (
            SELECT FROM tb_comment 
            WHERE id_recipe = NEW.id_recipe 
                AND id_member = NEW.id_member 
                AND rating IS NOT NULL 
                AND id != NEW.id   -- the id may be equal in case of update
    ) THEN
        RAISE EXCEPTION 'A user can only rate a recipe once.';
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS single_rating_tg ON tb_comment;
CREATE TRIGGER single_rating_tg
BEFORE INSERT OR UPDATE ON tb_comment
FOR EACH ROW
EXECUTE PROCEDURE single_rating();


CREATE OR REPLACE FUNCTION comment_date_precedence() RETURNS TRIGGER AS $$
DECLARE
    recipe_time timestamptz := (SELECT creation_time FROM tb_recipe WHERE id = NEW.id_recipe);
BEGIN
    IF NEW.post_time IS NOT NULL AND NEW.post_time < recipe_time THEN
        RAISE EXCEPTION 'The date/time of a comment/review must be after the recipe''s creation date. Comment id = (%)', NEW.id;
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS comment_date_precedence_tg ON tb_comment;
CREATE TRIGGER comment_date_precedence_tg
BEFORE INSERT OR UPDATE ON tb_comment
FOR EACH ROW
EXECUTE PROCEDURE comment_date_precedence();


CREATE OR REPLACE FUNCTION answer_date_precedence() RETURNS TRIGGER AS $$
DECLARE
    original_comment_time timestamptz := (SELECT post_time FROM tb_comment WHERE id = NEW.father_comment);
    answer_time timestamptz := (SELECT post_time FROM tb_comment WHERE id = NEW.id_comment);
BEGIN
    IF answer_time < original_comment_time THEN
        RAISE EXCEPTION 'The date/time of an answer must be after the original comment''s creation date. Comment id = (%), answer id = (%)', NEW.father_comment, NEW.id_comment;
    END IF; 
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS answer_date_precedence_tg ON tb_answer;
CREATE TRIGGER answer_date_precedence_tg
BEFORE INSERT OR UPDATE ON tb_answer
FOR EACH ROW
EXECUTE PROCEDURE answer_date_precedence();


CREATE OR REPLACE FUNCTION default_following_state() RETURNS TRIGGER AS $$
DECLARE
    member_visibility boolean := (SELECT visibility FROM tb_member WHERE id = NEW.id_followed);
BEGIN
    IF NEW.state IS NULL THEN
        IF member_visibility = TRUE THEN  -- if the member's profile is public
            NEW.state := 'accepted';
        ELSE
            NEW.state := 'pending';
        END IF; 
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS default_following_state_tg ON tb_following;
CREATE TRIGGER default_following_state_tg
BEFORE INSERT ON tb_following
FOR EACH ROW
EXECUTE PROCEDURE default_following_state();


CREATE FUNCTION name_search() RETURNS TRIGGER AS $$
DECLARE
    idiom regconfig := TG_ARGV[0];
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.search = to_tsvector(idiom, NEW.name);
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF NEW.name <> OLD.name THEN   
            NEW.search = to_tsvector(idiom, NEW.name);
        END IF;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


DROP TRIGGER IF EXISTS category_search_tg ON tb_category;
CREATE TRIGGER category_search_tg
BEFORE INSERT OR UPDATE ON tb_category
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');


DROP TRIGGER IF EXISTS users_search_tg ON tb_member;
CREATE TRIGGER users_search_tg
BEFORE INSERT OR UPDATE ON tb_member
FOR EACH ROW
EXECUTE PROCEDURE name_search('simple');


DROP TRIGGER IF EXISTS recipes_search_tg ON tb_recipe;
CREATE TRIGGER recipes_search_tg
BEFORE INSERT OR UPDATE ON tb_recipe
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');


DROP TRIGGER IF EXISTS groups_search_tg ON tb_group;
CREATE TRIGGER groups_search_tg
BEFORE INSERT OR UPDATE ON tb_group
FOR EACH ROW
EXECUTE PROCEDURE name_search('english');
```

#### 5.2. Database population

We tried putting the population script here, but gitlab wouldn't load the page properly (too heavy).


---

## Revision history

Changes made to the first submission:

1. Item 1
1. ..

---

GROUP2135, DD/MM/YY

Alexandre Abreu, up201800168@fe.up.pt (Editor)

Rafael Cristino, up201806680@fe.up.pt

Rui Pinto, up201806441@fe.up.pt

Tiago Gomes, up201806658@fe.up.pt