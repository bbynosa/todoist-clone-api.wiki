## Database schema

### Task

Column name|Data type|Notes
---|---|---
Id | Varchar(50) | UUID
Name | Varchar(300)|
Description | Varchar(500)
Due_date | Datetime
Is_complete | Boolean
Priority | Int | Either `1`,`2`,`3`,`4`
Author | Varchar(50) | `user_id` (`Users` table is TBD) 
Created_at | Datetime
Updated_at | Datetime



</div>

<!--EndFragment-->
</body>

</html>
