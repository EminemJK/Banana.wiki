> Developer: Lio.Huang

| Package | NuGet Stable | NuGet Pre-release | Downloads |
| ------- | ------------ | ----------------- | --------- |
| [Banana.Uow](https://www.nuget.org/packages/Banana.Uow/) | [![Banana.Uow](https://img.shields.io/nuget/v/Banana.Uow.svg)](https://www.nuget.org/packages/Banana.Uow/)  | [![Banana.Uow](https://img.shields.io/nuget/vpre/Banana.Uow.svg)](https://www.nuget.org/packages/Banana.Uow/) | [![Banana.Uow](https://img.shields.io/nuget/dt/Banana.Uow.svg)](https://www.nuget.org/packages/Banana.Uow/) |
| [Banana.Utility](https://www.nuget.org/packages/Banana.Utility/) | [![Banana.Utility](https://img.shields.io/nuget/v/Banana.Utility.svg)](https://www.nuget.org/packages/Banana.Utility/)  | [![Banana.Utility](https://img.shields.io/nuget/vpre/Banana.Utility.svg)](https://www.nuget.org/packages/Banana.Utility/) | [![Banana.Utility](https://img.shields.io/nuget/dt/Banana.Utility.svg)](https://www.nuget.org/packages/Banana.Utility/) |

### Instructions
#### Register database links
``` csharp
 ConnectionBuilder.ConfigRegist("connection string", Banana.Uow.Models.DBType.SqlServer);
```
#### Entity
Introducing namespaces：
``` csharp
using Banana.Uow.Models;
```
Create entity：
``` csharp
   [Table("T_Student")]
   public class Student : IEntity
   {
      // if Oracle db
     //[Key("user_sequence")]
       [Key]
       public int Id { get; set; }
       public string Name { get; set; }
       public int Sex { get; set; }
       public int ClassId { get; set; }
       [Computed]
       public DateTime Createtime { get; set; }
       [Column("UserNameFiel")]
       public string UserName { get; set; }
   }
```
Attribute description：
*  Table：Defines the name of a table to use in Dapper commands.
*  Key：Specifies that this field is a primary key in the database（"Oracle" needs to set up the sequence）.
*  ExplicitKey：Specifies that this field is a explicitly set primary key in the database.
*  Computed：Specifies that this is a computed column, This column is not updated.
*  Write：Specifies whether a field is writable in the database.
*  Column：Specifies that this is a column name.
*  ExceptUpdate: Specifies that no Upate operation is required for this column.
#### Repository and use
#### 3.1 CRUD
``` csharp
    var repo = new Repository<Student>();
    //Returns a single entity by a single id from table "Ts". 
    var model = repo.Query(7);

    //returning the data list typed as T.
    var list = repo.QueryList("where Name like @Name", new { Name = "%EminemJK%" });

    //returning the paging data typed as T
    var page1 = repo.QueryList(1,5);
    var page2 = repo.QueryList(2,5);
    … …
    var page0 = repo.QueryList(1, 10, "where ID>@Id", new { Id = 2 }, "id", false);

    //Delete entity in table "Ts".
    boo b = repo.Delete(model);
    boo b = repo.Delete(new Category(){ Id =7 });

    //Updates entity in table "Ts"
    bool model = repo.Update(model);

    //Inserts an entity into table "Ts" and returns identity id or number of inserted rows if inserting a list.
    int id = (int)repo.Insert(new Student() { Name = "EminemJK",… … });

    //Batch Insert
    bool b = repo.InsertBatch(sql,List);

    //Execute insert SQL.
    int res = repo.Execute(sql,param);
```
#### 3.2 Used to access multiple databases
``` csharp
    var dbA = "dbStoreA";
    var dbB = "dbStoreA";
    ConnectionBuilder.ConfigRegist("strConnA", DBType.SqlServer2012, dbA);
    ConnectionBuilder.ConfigRegist("strConnB", DBType.SqlServer2012, dbB);
    
    var userInfo_ReadRepo = new Repository<Student>(dbA); 
    var userInfo_WirteRepo = new Repository<Student>(dbA);
    Your code ……
```
#### Unit of work
``` csharp
using (UnitOfWork uow = new UnitOfWork())
{
       var studentRepo = uow.GetRepository<Student>();
       var model = new Student("EminemJK");
       var sid = studentRepo.Insert(model);

       var classRepo = uow.GetRepository<MClass>();
       var cid = classRepo.Insert(new MClass("Fifth Grade"));
       if (sid > 0 && cid > 0)
       {
            uow.Commit();
       }
       else
       {
            uow.Rollback();
       }
}
```
Used to access multiple databases
``` csharp
using (UnitOfWork uow = new UnitOfWork(IDbConnection context))
{
      Your code
}
```
OR
``` csharp
using (UnitOfWork uow = new UnitOfWork("dbKey"))
{
      Your code
}
```