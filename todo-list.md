This is my page for trireme improvements.  It is not an official page in any way.

* I added support for data migrations but they are currently in their own directory.  For long term maintainability, data migrations should run at the right spot in the schema migration timeline.  This might work better if data migrations and schema migrations were mixed together in the same directory.  It would make sort order more obvious.
* Data migration support has the python executable path hardcoded.  Turn this into a config setting.
* Contemplate automating an environment for testing.  What if we used docker environments for this?
* On Line 118 of cassandra.py, the script fails if it finds a migration in the db for which there is no corresponding file on disk.  Fix.