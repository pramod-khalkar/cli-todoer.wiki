Welcome to the cli-todoer wiki!

### Features supported as of now

```
todo add “My first todo note in default section”
todo add “My first todo note in section 1” —section 1 
todo list
todo list —note
todo list —section 1
todo list —section
todo delete
todo delete —section 1
todo delete —note 1
todo update —section 1 "I am updating section 1 title“
todo update —section 1 —note 1 "I am updating first note of section 1“

Note: Here you can use full name "--section , --note OR -s , -n 

```


### Approach to be implemented

section | note | text | priority
-- | -- | -- | --
1 | 1 | A | 10
1 | 2 | B | 9
2 | 1 | A | 8
2 | 2 | B | 7

- Sample db storage payload with single file storage (design considering quick and short notes)

```
{
  "sections": [
    {
      "name": "Testing",
      "notes": [
        {
          "index": 1,
          "text": "something in another",
          "priority": 0,
          "createdAt": 1751791580.375059000,
          "modifiedAt": 1751791580.375065000
        },
        {
          "index": 2,
          "text": "something in another455",
          "priority": 0,
          "createdAt": 1751791612.410056000,
          "modifiedAt": 1751791612.410061000
        }
      ]
    },
    {
      "name": "ftest",
      "notes": [
        {
          "index": 1,
          "text": "my first note in section ftest",
          "priority": 0,
          "createdAt": 1751794842.395069000,
          "modifiedAt": 1751794842.395075000
        },
        {
          "index": 2,
          "text": "ftest 2 replaced and updated",
          "priority": 0,
          "createdAt": 1751794867.099520000,
          "modifiedAt": 1751795149.973011000
        },
        {
          "index": 3,
          "text": "my 3 note in section ftest",
          "priority": 0,
          "createdAt": 1751794881.000347000,
          "modifiedAt": 1751794881.000352000
        }
      ]
    },
    {
      "name": "global",
      "notes": [
        {
          "index": 1,
          "text": "global 1 note",
          "priority": 0,
          "createdAt": 1751795030.708736000,
          "modifiedAt": 1751795030.708741000
        },
        {
          "index": 2,
          "text": "global 2 replaced and updated",
          "priority": 0,
          "createdAt": 1751795035.539053000,
          "modifiedAt": 1751795548.945055000
        }
      ]
    }
  ]
}

```
### Technology stack and libraries
- Java 
- [picocli](https://picocli.info/#_overview) library for CLI args parsing
- [lanterna](https://github.com/mabe02/lanterna) lib for TUI
- Persistent local file storage (single file)
- Gradle build tool
- `Google java format` for code formatting 
- [lombok](https://projectlombok.org/setup/gradle) for boilerplate code


### Todo Task

- Need to add code formatter during build
- Review code 
- handle errors in log files