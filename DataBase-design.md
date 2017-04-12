# DataBase  design
- SQLite3

#### table
##### info
- id
- column_number
- studentid
- lastname_hiragana
- firstname_hiragana
- lastname_kanji
- firstname_kanji
- slack
##### create database
```sqlite3 : SoreNyokki.sqlite3
CREATE TABLE info(
id INTEGER NOT NULL PRIMARY KEY,
column_number TEXT
studentid TEXT
lastname_hiragana TEXT
firstname_hiragana TEXT
lastname_kanji TEXT
firstname_kanji TEXT
slack TEXT
);
```