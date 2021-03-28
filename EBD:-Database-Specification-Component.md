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

> Brief presentation of the artefact goals.

### 1. Database Workload

> A study of the predicted system load (database load), organized in subsections.

#### 1.1. Tuple Estimation

> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | Table1 | units | dozens |
| R02 | Table2 | units | dozens |
| R03 | Table3 | units | dozens |
| R04 | Table4 | units | dozens |

#### 1.2. Frequent Queries

> Most important queries (SELECT) and their frequency.

| **Query** | SELECT01 |
|-----------|----------|
| **Description** | One sentence describing the query goal |
| **Frequency** | magnitude per time |
| `SQL code` |  |

#### 1.3. Frequent Updates

> Most important updates (INSERT, UPDATE, DELETE) and their frequency.

| **Query** | UPDATE01 |
|-----------|----------|
| **Description** | One sentence describing the query goal |
| **Frequency** | magnitude per time |
| `SQL code` |  |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index** | IDX01 |
|-----------|-------|
| **Related queries** | SELECT01, ... |
| **Relation** | Relation where the index is applied |
| **Attribute** | Attribute where the index is applied |
| **Type** | B-tree, Hash, GiST or GIN |
| **Cardinality** | Attribute cardinality: low/medium/high |
| **Clustering** | Clustering of the index |
| **Justification** | Justification for the proposed index |
| `SQL code` |  |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

| **Index** | IDX01 |
|-----------|-------|
| **Related queries** | SELECT01, ... |
| **Relation** | Relation where the index is applied |
| **Attribute** | Attribute where the index is applied |
| **Type** | B-tree, Hash, GiST or GIN |
| **Clustering** | Clustering of the index |
| **Justification** | Justification for the proposed index |
| `SQL code` |  |

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code` |  |

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| SQL Reference | Transaction Name |
|---------------|------------------|
| Justification | Justification for the transaction. |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code` |  |

### 5. Complete SQL Code

> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.

#### 5.1. Database schema

#### 5.2. Database population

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