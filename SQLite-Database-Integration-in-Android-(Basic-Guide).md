Introduction

SQLite is a lightweight relational database embedded into the Android OS. It is ideal for mobile apps that need local data storage without relying on constant internet connectivity. MyWellness Tracker uses SQLite to store user journal entries, mood logs, and habits even when offline, ensuring users can continue tracking their wellness regardless of network availability.

Creating a Database Helper Class

To create and manage an SQLite database in Android, extend the SQLiteOpenHelper class. This class helps create, upgrade, and maintain the app’s database schema.

class WellnessDBHelper(context: Context) : SQLiteOpenHelper(context, "WellnessDB", null, 1) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE Journal(id INTEGER PRIMARY KEY AUTOINCREMENT, date TEXT, entry TEXT)")
        db.execSQL("CREATE TABLE Mood(id INTEGER PRIMARY KEY AUTOINCREMENT, date TEXT, mood TEXT)")
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS Journal")
        db.execSQL("DROP TABLE IF EXISTS Mood")
        onCreate(db)
    }
}

CRUD Operations

CRUD stands for Create, Read, Update, and Delete — the core actions used to manage data.

* Create (Insert)
val db = dbHelper.writableDatabase
val values = ContentValues().apply {
    put("date", "2025-07-30")
    put("entry", "Feeling relaxed today after yoga.")
}
db.insert("Journal", null, values)

* Read
val cursor = db.query("Journal", null, null, null, null, null, "date DESC")
while (cursor.moveToNext()) {
    val entry = cursor.getString(cursor.getColumnIndexOrThrow("entry"))
    // Display or use the entry
}

* Update
val values = ContentValues().apply {
    put("entry", "Updated journal text here")
}
db.update("Journal", values, "id = ?", arrayOf("1"))

* Delete
db.delete("Journal", "id = ?", arrayOf("1"))

Connecting to the UI
For example, your Journal Entry Page wireframe should include:

* EditText for entry input

* Save Button triggering insert()

* RecyclerView to list past entries using query()

This allows data collected from the user interface to be stored and retrieved from SQLite.

Offline and Sync Strategy
SQLite provides reliable offline storage, which is crucial when users lose connectivity. You can enhance your app with Firebase Sync:

* Store to SQLite offline

* When the internet returns, sync to Firebase Realtime Database

This creates a seamless experience where no data is lost.

Wireframe Diagram Example
Screen: Journal Entry Page
+-------------------------+
| Journal Entry (EditText)|
|-------------------------|
| [ Save Entry Button ]   |
|-------------------------|
| Entry List (RecyclerView) |
| - 2025-07-29: Felt happy |
| - 2025-07-28: Tired but good |
+-------------------------+

Using GCP Credits
Google Cloud Platform (GCP) credits (often provided through GitHub Student Developer Pack) can be used to:

* Host backups of the SQLite database in Cloud Storage

* Migrate SQLite data to Cloud SQL for advanced querying

* Use Firebase/Firestore for real-time features

* Enable Cloud Functions to automate syncing, alerts, or reminders

Summary
SQLite is a foundational skill for Android developers. It helps manage local data efficiently and integrates smoothly with the Android UI. By understanding how databases work in app design, developers can ensure secure, functional, and scalable applications. GCP offers opportunities to extend these features into the cloud affordably.