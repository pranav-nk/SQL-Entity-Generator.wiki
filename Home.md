The classes in this repository can be used as follows

            SQLTable wd = new SQLTable();
            wd.TableName = "Employee";
            wd.Columns = new List<string> { "Department" };

            SQLTable dep = new SQLTable();
            dep.TableName = "Department";
            dep.Columns = new List<string> { "DepartmentName" };

            SQLRelation rel = new SQLRelation();
            rel.LeftTable = wd;
            rel.RightTable = dep;
            rel.LeftColumn = "Department";
            rel.RightColumn = "DepartmentId";

            SQLView view = new SQLView();
            view.Tables.Add(wd);
            view.Tables.Add(loc);
            view.Relationships.Add(rel);

            TextBox1.Text = view.GenerateSelectStatement();

