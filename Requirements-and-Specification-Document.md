# **_Club For You_**  
## Requirements and Specification Document
_09/24/2019, version 1.0_  

### 1. Project Abstract

**Club 4 U** is a club related service where one can find informations about all clubs and apply to them as a club joiner, manage them as a club manager, or even make a new club. **Club 4 U** recommends a proper club for a joiner who looks for a new club and provides him a detailed information about the club. Using **Club 4 U**, a manager can promote their club to the like-minded people with their own desired form of promotion poster and application. For users who want to make a new club, **Club 4 U** provides a board to gather members to join in, and accept them as a new formal club in **Club 4 U** when they reach to their goal.

After providing services based on clubs in SNU, it is possible to expand the scope to academy and small meetings, and then to intercollegiate clubs.

### 2. Customer

1. Club Managers - who want to advertise their club
2. Club Joiners - who want to join a club
3. Club Makers - who want to gather people to make a new club

* Future customer (who will be targeted later)
  - Not only for SNU students, but also other university, college students
  - People who wants to join/advertise/make **intercollegiate** clubs, academy, small meeting

### 3. Competitive Landscape

1. SNULife PR Board / Everytime

    - On this bulletin board, you can promote on-campus and off-campus organizations, including clubs and conferences. Club recruitment announcements are also available. It is not easy to see because it is just a list of posts and there is no classification system between clubs and societies. You can check the recruitment announcement of the club and also learn how to recruit only through search. Also, even if you know how to recruit, you will have to go through the troublesome process of filling out specific forms of application and sending an e-mail to the president.
With Club 4 U, users can easily find interested club and how to recruit in well-organized service. And they can immediately apply the club through 'Club Application Integration System'.

1. CampusPick

    - Since Campuspick aims intercollegiate clubs, there is little information with clubs in SNU.
Club 4 U have detail information about SNU clubs, so we can target SNU students.

* Other differences

  - Show Acceptance Rate for each clubs
  - Give Announcement for club maker when target number of joiner gathered.

### 4. User Stories

## 1. Sign Up
* Actors
  - All users
* Precondition
  - Users are not logged in
* Trigger
  - User clicks on the "Sign Up" button
* Scenario
  - User fills out "ID", "Password", "Password Confirmation", "E-mail"
  - User select interest category
  - User clicks 'confirm' button to complete sign up. Then user can show alert message "Sign up Success"
* Exception
  - User does not fill all essential blanks and click 'confirm' button
* Acceptance Test
```
Given user are in any page with 'Sign up' button
When user click 'Sign up' button
Then user should redirect to sign up page

Given user does not fill all essential blanks
When user click 'confirm' button
Then user should see alert with information about omitted blanks 

Given user fill all essential blanks
When user click 'confirm' button
Then user should see 'Sign up Complete' alert and redirect to main page
```

## 2. Log In
* Actors
  - All users
* Precondition
  - Users who registered Club 4 U and are not logged in
* Trigger
  - User clicks on the "Sign In" button
* Scenario
  - User fills out "ID", "Password".
  - User clicks 'Sign In' button. 
* Exception
  - User does not fill ID or password
  - ID and password are not valid
* Acceptance Test
```
Given filled ID and password are not valid
When user click 'Sign In' button
Then user should see 'Wrong ID or Password' alert

Given filled ID and password are valid
When user click 'Sign In' button
Then user success log in with no alert
```

## 3. View Club List
* Actors
  - Club joiner
* Precondition
  - Users should be logged in
* Trigger
  - User clicks on the "Main Page" button
* Scenario

* Exception
* Acceptance Test
```


```



## 4. View Detail Club Advertisement
* Actors
  - Club joiner
* Precondition
  - Club Card exists on main page.
* Trigger
  - User clicks specific club card.
* Scenario
  - User clicks club card.
  - Club Detail Modal display title, poster, tag, description, manager name. And there is 'Like button and Apply button, close button.
* Exception
* Acceptance Test
```
Given user is in Main Page
when user click Club Card
Then user should see Modal for corresponding club detail

Given user is watching club detail modal
When user click 'Like' button
Then user should see 'Like' button toggled.

Given user is watching club detail modal
When user click close button
Then club detail modal closed.
```

## 4. Apply Club
* Actors
  - Club joiner
* Precondition
  - Users should be logged in and watching club detail modal
* Trigger
  - User clicks 'Apply' button
* Scenario
  - User clicks 'Apply' button and redirect to application page.
  - Page has forms of application which are written by corresponding club manager.
  - User fills blanks in application and clicks 'Apply' button in application page.
* Exception
  - User does not fill all essential blanks and clicks 'Apply' button
  - User does not fill blanks between minimum length and maximum length and clicks 'Apply' button
* Acceptance Test
```
Given user is watching club detail modal
When user click 'Apply' button
Then user should redirect to club application page

Given user is in club application page
When user click 'Main Page' or 'Board' or 'My Page' button
Then user should see confirmation pop-up with 'Are you sure? the change will be lost'

Given user are watching confirmation pop-up
When user accept the confirmation
Then user should leave application page

Given user are watching confirmation pop-up
When user dismiss the confirmation
Then user should stay application page

Given user does not fill all essential blanks
When user click 'Like' button
Then user should see alert with information about omitted blanks

Given user does not fill blanks between minimum length and maximum length
When user click 'Like' button
Then user should see alert 'You should write in length between <minimum length> and <maximum length>' with information about corresponding blanks
```



* future iteration (which will be implemented but not specified yet)
  - User should confirm their e-mail with SNU mail.
  - User can temporary save their application 

### 5. User Interface Requirements

![mockup](https://user-images.githubusercontent.com/44594966/66248977-8249cb00-e768-11e9-9f8c-43758f4473a6.jpg)

ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ  
*__Document Revision History>__*
* _Rev. 1.0 ㅡ 2019-09-24 ㅡ initial version_
