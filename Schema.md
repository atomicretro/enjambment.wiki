## users
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>username</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>password digest</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>session token</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on username, unique: true
* index on session_token, unique: true

## poems
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>body</td>
    <td>text</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>author_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on title, user_id

## comments
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>body</td>
    <td>text</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on user_id

## annotations
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>body</td>
    <td>text</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>poem_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>line_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on user_id, poem_id, line_id

## authors
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>birth_date</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>death_date</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>picture_url</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on name

## upvotes
<table style="width:100%">
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>number</td>
    <td>integer</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>comment_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on user_id, number, comment_id
* comment_id may refer to both comments and annotations