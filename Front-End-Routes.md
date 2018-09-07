Frontend Routes
-----------------

The components are organized as follows:

-	Root
	- App
		- NavBar
		- (main component)
		- Footer
----------------------------

- ``` / ```
	- Landing
	- Login
	- Signup
	- Searchbar

- ``` / ``` <- current user logged in. (```/feed```)
	- PhotoIndex (of other users) [
		- PhotoIndexItem
		- 
- ```/home``` or ```/photos/username``` or ```/username```
	- Profile
	- Photos (PhotoIndex)
	- 
- ```/home/albums``` or ```/photos/username/albums``` or ```/username/albums```
	- AlbumIndex
		- AlbumIndexItem
		- 
- ```/photos/username/photoId```
	- Photo
	- Favorite *bonus
	- Comments
		- Photo's Comments
	- Tags
	- Album
	- Photo edit

- ```/photos/upload``` or ```/home/upload```
	- Photo upload


