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
    <td>commentable_id</td>
    <td>integer</td> 
    <td>not null, polymorphic, indexed, foreign key</td>
  </tr>
  <tr>
    <td>commentable_type</td>
    <td>string</td> 
    <td>not null, options: poem || annotation</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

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
    <td>starting_character</td>
    <td>integer</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>ending_character</td>
    <td>integer</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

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
    <td>n/a</td>
  </tr>
  <tr>
    <td>death_date</td>
    <td>datetime</td> 
    <td>n/a</td>
  </tr>
  <tr>
    <td>picture_url</td>
    <td>string</td> 
    <td>n/a</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

## votes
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
    <td>score</td>
    <td>integer</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>votable_id</td>
    <td>integer</td> 
    <td>not null, polymorphic, indexed, foreign key</td>
  </tr>
  <tr>
    <td>votable_type</td>
    <td>string</td> 
    <td>not null, options: poem || comment || annotation</td>
  </tr>
  <tr>
    <td>timestamps</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>

* validates user_id, uniqueness: { scope: [id, votable_id] }
</table>