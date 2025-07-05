Welcome to the cli-todoer wiki!

### Features supported as of now

```
todo add “My first todo note in default section”
todo add “My first todo note in section 1” —sec 1 
todo list
todo list —note
todo list —sec 1
todo list —sec
todo delete
todo delete —sec 1
todo delete —note 1
todo update —sec 1 "I am updating section 1 title“
todo update —sec 1 —note 1 "I am updating first note of section 1“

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
  "section": [
    {
      "id": "1",
      "title": "Sample section"
    }
  ],
  "note": [
    {
      "id": "1",
      "section_id": "1",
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
- [lombok](https://projectlombok.org/setup/gradle) for boilerplate code


### Todo Task

- Need to add code formatter during build
- Review code 
- handle errors in log files