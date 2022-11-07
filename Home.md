# CW1 Assessment: Testing by Ethan Smith
## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.
## Main Features
The application has the following features:
* Add a new song to the list of songs
* Remove a new song from the list of songs
* Print a list of all the songs stored
* Print a list of songs over a given number of plays
## Testing
### Main Menu
![](https://github.com/es9dpw/Ethan-Smith-CO452-CW1/blob/main/Wiki_Images/Main%20Menu.png)
### Add Song
![](https://github.com/es9dpw/Ethan-Smith-CO452-CW1/blob/main/Wiki_Images/Add%20Song.png)
### Remove Song
![](https://github.com/es9dpw/Ethan-Smith-CO452-CW1/blob/main/Wiki_Images/Remove%20Song.png)
### List All Songs
![](https://github.com/es9dpw/Ethan-Smith-CO452-CW1/blob/main/Wiki_Images/List%20All%20Songs.png)
### List Top Songs
![](https://github.com/es9dpw/Ethan-Smith-CO452-CW1/blob/main/Wiki_Images/List%20Top%20Songs.png)
### Black Box Tests on Menu Choice
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Menu Choice | 1 | Add song called | Add song called | ok |
| Menu Choice | 2 | Remove song called | Remove song called | ok |
| Menu Choice | 3 | List songs called | List songs called | ok |
| Menu Choice | 4 | List top songs called | List top songs called | ok |
| Menu Choice | 5 | Exit program | Exit program | ok |
| Menu Choice | 0 | Error Message | Error Message | try again |
| Menu Choice | 6 | Error Message | Error Message | try again |
| Menu Choice | two | Error Message | Error Message | try again |
### Black Box Tests on Add Song
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Add Song | Song: "Holiday" Artist: "Green Day" Plays: "116219539" | Add song | Add song | ok |
### Black Box Tests on Remove Song
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Remove Song | Song: "Holiday" | Remove Song | Remove song | ok |
| Remove Song | Song: "Non-Existent Song" | Song not found | Song not found | return to main menu |
### Black Box Tests on Print Songs
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| List Songs | option: "3" | List All Songs | List All Songs | ok |
| List Top Songs | Minimum Plays: "0" | List 10 Songs | List 10 Songs | ok |
| List Top Songs | Minimum Plays: "100000000" | List 7 Songs | List 7 Songs | ok |
| List Top Songs | Minimum Plays: "1000000000" | List 3 Songs | List 3 Songs | ok |
