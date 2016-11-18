DB テーブル

関係
studentとdocumentで1対多

# student
| column name | type        |
|:------------|------------:|
| id          |  Integer    |
| student_number  |  String     |
| name        |  String     |
| password    |  String     |
| is_admin    |  Bool       |

# document
| column name | type        |
|:------------|------------:|
| id          |  Integer    |
| file_name   |  String     |
| number      |  Integer    |
| title       |  String     |
| category    |  String     |
| date        |  Date       |
| student_id  |  Integer    |
