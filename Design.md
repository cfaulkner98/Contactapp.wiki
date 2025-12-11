# Design Decision

- Database (SQLite3): Lightweight/ built in with python for persistent storage.
- In-Memory list: allows fast sorting and quick and easy loading of the contacts.
- Prevention of Duplicates: "UNIQUE" constraint on phone numbers ensures no duplicates.
- Sorting: all contacts are ordered alphabetically by name just like a real world contacts application in phones.
- Search: SQL SELECT allows fast lookups by name