DB テーブル

関係
student has many document
student has one 

# student
| column name | type        |
|:------------|------------:|
| id          |  Integer    |
| student_id  |  String     |
| name        |  String     |
| password    |  String     |
| is_admin    |  Bool       |

# document
| column name | type        |
|:------------|------------:|
| id          |  Integer    |
| file_name   |  String     |
| number      |  Integer    |
| title       |  Bool       |
| category    |  String     |
| date        |  Date       |


# StudentDocument
| column name | type        |
|:------------|------------:|
| student_id  |  Integer    |
| document_id |  Integer    |

