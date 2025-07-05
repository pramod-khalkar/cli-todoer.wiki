Welcome to the cli-todoer wiki!

### Features supported as of now

```
todo add “notes to be added”
todo add “notes to be added” —sec 1
todo list
todo list —note
todo list —sec 1
todo list —sec
todo delete
todo delete —sec 1
todo delete —note 1
todo update —sec 1 “updated section”
todo update —sec 1 —note 1 “updated notes”
```


### Approach to be implemented

section | note | text | Priority
-- | -- | -- | --
1 | 1 | A | 10
1 | 2 | B | 9
2 | 1 | A | 8
2 | 2 | B | 7

- Sample db storage payload with single file storage (design considering quick and short notes)

```
{
  "section": [
    {
      "id": 1,
      "title": "Sample section"
    }
  ],
  "note": [
    {
      "id": 1,
      "sec_id": 1,
      "txt": "Sample note",
      "priority": 1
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


### Todo Task

- Need to add code formatter during build
- Review code 