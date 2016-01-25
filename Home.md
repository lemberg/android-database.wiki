Android Database library enables to create and register one or several databases, flexibly manage operations with table information, handle database migration tasks.

In order to create a database developer just need to describe database structure. For this developer should implement Database Helper extending `BaseSQLiteOpenHelper`.

Example (`DatabaseHelper`):
```java
public class DatabaseHelper extends BaseSQLiteOpenHelper {

    public static final String DB_NAME = "dao_test_database.db";
    public static final int DB_VERSION = 1;

    public DatabaseHelper(Context context) {
        super(context, DB_NAME, null, DB_VERSION);
    }

    @Override
    public List<TableInfo> getTablesInfo(Context context) {
        List<TableInfo> list = new ArrayList<>();

        list.add(new TableInfo(Tables.Contacts.NAME, Queries.CREATE_TABLE_CONTACTS));

        return list;
    }
}
```
[Implementation you can find here](https://github.com/lemberg/android-database/blob/master/sample/src/main/java/com/ls/databasedemo/model/db/DatabaseHelper.java)

Tables structure should be described using `TableInfo`. There should be described table name and a query to create database table.

Structure of the database table:
```java
public class Tables {

   public static class Contacts {

       public static final String NAME = "contacts";

       public static final String COLUMN_ID = "_id";
       public static final String COLUMN_FIRST_NAME = "first_name";
       public static final String COLUMN_LAST_NAME = "last_name";
       public static final String COLUMN_EMAIL = "email";
   }
}
```

SQL query to create database table:
```java
public class Queries {

    public static final String CREATE_TABLE_CONTACTS = "CREATE TABLE IF NOT EXISTS " 
            + Tables.Contacts.NAME
            + " ("
            + Tables.Contacts.COLUMN_ID + " INTEGER PRIMARY KEY,"
            + Tables.Contacts.COLUMN_FIRST_NAME + " TEXT,"
            + Tables.Contacts.COLUMN_LAST_NAME + " TEXT,"
            + Tables.Contacts.COLUMN_EMAIL + " TEXT"
            + ");";
}
```

Developer can handle database migration while upgrading or downgrading using Migration Tasks. For this developer should extend ` MigratableSQLiteOpenHelper`. In this case for each database version should be made individual migration task.
```java
public class DatabaseHelper extends MigratableSQLiteOpenHelper {
	
    //code omitted

    public static final int DB_VERSION = 2;

    @Override
    public Map<Integer, IMigrationTask> getUpgradeMigrationTasks(Context context) {
        Map<Integer, IMigrationTask> map = new HashMap<>();

        //it will be used while migration from 1 to 2 versions. Example code
        map.put(DB_VERSION, new DefaultUpgradeMigrationTask(getTablesInfo(context)));
        return map;
    }
}
```
[Implementation you can find here](https://github.com/lemberg/android-database/blob/master/sample/src/main/java/com/ls/databasedemo/model/db/DatabaseHelper.java)

The flexible way to manage database operations is implementation Data Access Objects (DAO). Developer should extend `BaseDAO<Key, Entity>` which adds ability to access data of database table. Using DAOs developer can save, update, delete, select data of database table. Developer can add additional functionality into DAO using database controller (`Database`) . It can be got by method getDatabase().

Example of DAO:
```java
public class ContactDAO extends BaseDAO<Long, Contact> implements EntityConverter<Contact> {

    public ContactDAO(DatabaseRegister databaseRegister) {
        super(databaseRegister);
    }

    @Override
    protected String getDatabaseName() {
        return DatabaseHelper.DB_NAME;
    }

    @Override
    protected String getTableName() {
        return Tables.Contacts.NAME;
    }

    @Override
    protected SearchCondition getSearchCondition(Long key) {
        return new SearchCondition(
                Tables.Contacts.COLUMN_ID + "=?",
                new String[]{
                        String.valueOf(key)
                }
        );
    }

    @Override
    protected String getOrderBy() {
        return Tables.Contacts.COLUMN_ID;
    }

    @Override
    protected EntityConverter<Contact> getEntityConverter() {
        return this;
    }

    @Override
    public ContentValues toContentValues(Contact contact) {
        ContentValues contentValues = new ContentValues();

        contentValues.put(Tables.Contacts.COLUMN_ID, contact.getId());
        contentValues.put(Tables.Contacts.COLUMN_FIRST_NAME, contact.getFirstName());
        contentValues.put(Tables.Contacts.COLUMN_LAST_NAME, contact.getLastName());
        contentValues.put(Tables.Contacts.COLUMN_EMAIL, contact.getEmail());

        return contentValues;
    }

    @Override
    public Contact toEntity(CursorParser parser) {
        Contact contact = new Contact();

        contact.setId(parser.readLong(Tables.Contacts.COLUMN_ID));
        contact.setFirstName(parser.readString(Tables.Contacts.COLUMN_FIRST_NAME));
        contact.setLastName(parser.readString(Tables.Contacts.COLUMN_LAST_NAME));
        contact.setEmail(parser.readString(Tables.Contacts.COLUMN_EMAIL));

        return contact;
    }
}
```
[Implementation you can find here](https://github.com/lemberg/android-database/blob/master/sample/src/main/java/com/ls/databasedemo/model/db/dao/ContactDAO.java)

Entity Structure that reflects database table structure:
```java
public class Contact {

   private long id;
   private String firstName;
   private String lastName;
   private String email;

   //getters and setters
}
```
[Implementation you can find here](https://github.com/lemberg/android-database/blob/master/sample/src/main/java/com/ls/databasedemo/model/db/entity/Contact.java)

Developer should make database manager that encapsulates `DatabaseRegister` and set of DAOs. System should contain only one instance of `DatabaseRegister` to prevent issues related to database working and synchronization. In this case Database Manager can be implemented as singleton pattern.

Example of Database Manager:
```java
public class DatabaseManager {

    private static DatabaseManager INSTANCE;

    public synchronized static void init(Context context) {
        if (INSTANCE == null) {
            INSTANCE = new DatabaseManager(context);
        }
    }

    public synchronized static DatabaseManager getInstance() {
        if (INSTANCE == null) {
            throw new IllegalStateException("Manager is not initialized. Please call init(...) to initialize manager.");
        }

        return INSTANCE;
    }

    private DatabaseRegister databaseRegister;
    private ContactDAO contactDAO;

    private DatabaseManager(Context context) {
        Context appContext = context.getApplicationContext();

        databaseRegister = new DatabaseRegister(appContext);

        contactDAO = new ContactDAO(databaseRegister);
    }
	
    //code omitted	
}
```
[Implementation you can find here](https://github.com/lemberg/android-database/blob/master/sample/src/main/java/com/ls/databasedemo/model/db/DatabaseManager.java)

 Database Manager can be initialized in `Application` class, also database instances can be registered there:
```java
public class App extends Application {

   @Override
   public void onCreate() {
       super.onCreate();

       DatabaseManager.init(this);
       DatabaseManager.getInstance().registerDatabase(new DatabaseHelper());
   }
}
```

See full example on [sample project](https://github.com/lemberg/android-database/tree/master/sample/src/main/java/com/ls/databasedemo).