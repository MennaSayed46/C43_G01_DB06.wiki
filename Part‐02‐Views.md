# 📁 Part 02 – Views

This section includes the required SQL Server `Views` using ITI, Company, and IKEA_Company_DB databases.  
The views may include filtering, joins, schema binding, encryption, and modification control.

---

## ITI DB

-  View: Student Full Name + Course Name where Grade > 50  
-  Encrypted View: Instructor Name + Topic Name  
-  View with Schema Binding: Instructor Name + Department for "Java"/"SD"  
-  View V1: Students from Alex/Cairo  
    - Prevent this update:  
      `UPDATE V1 SET st_address='tanta' WHERE st_address='alex'`

---

##Company DB

-  View: Project Name + Number of Employees in each project

---

##IKEA_Company_DB

- View `v_clerk`: Emp#, Project#, Hire Date for all Clerks  
- View `v_without_budget`: All project data (no budget column)  
- View `v_count`: Project Name + Number of Jobs in each  
- View `v_project_p2`: Emp# for project 'p2' (based on `v_clerk`)  
- Modify `v_without_budget`: Show only data for project p1 and p2  
- Delete Views: `v_clerk`, `v_count`  
- View: Emp# + Last Name for department number = 'd2'  
- Filter Last Names with the letter **"J"** using the view from question 7  
- View `v_dept`: Dept# + Dept Name  
    - Insert a new row: Dept# = 'd4', Name = 'Development'  
- View `v_2006_check`: Emp#, Project#, Enter_Date in **2006 only**  
    - Allow only inserts that match this condition

---

📌 Use `CREATE VIEW`, `WITH SCHEMABINDING`, and `WITH ENCRYPTION` where appropriate.  
💡 Ensure you test `INSERT`, `UPDATE`, `DELETE` operations where specified.
