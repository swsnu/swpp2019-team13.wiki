## 1. Project Abstract

There are many difficulties in applying to a club. Because each club has their own applying procedure, we have to get specific information only by directly contacting to the person related in the club. Similar problems exist on the other side. A club manger does not have a proper integrated platform to promote their club or attract people to their club.

**Club4U** is a club related service where one can find information about all clubs and apply to them as a club joiner, manage them as a club manager, or even make a new club. **Club4U** recommends a proper club for a joiner who looks for a new club and provides him a detailed information about the club. Using **Club4U**, a manager can promote their club to the like-minded people with their own desired form of promotion poster and application. For users who want to make a new club, **Club4U** provides a board to gather members to join in, and accept them as a new formal club in **Club4U** when they reach to their goal.

After providing services based on clubs in SNU, it is possible to expand the scope to academy and small meetings, and then to intercollegiate clubs.

## 2. Customer

1. Club Managers - who want to advertise their club
2. Club Joiners - who want to join a club
3. Club Makers - who want to gather people to make a new club

* Future customer (who will be targeted later)
  - Not only for SNU students, but also other university, college students
  - People who wants to join/advertise/make **intercollegiate** clubs, academy, small meeting

## 3. Competitive Landscape

1. SNULife PR Board / Everytime
    - On this bulletin board, you can promote on-campus and off-campus organizations, including clubs and conferences. Club recruitment announcements are also available. However, it is not easy to see those things because it is just an unsorted list of posts and there is no proper classification system between clubs and societies. You have to check the recruitment announcement of the club and learn how to apply only by directly search for a specific club.
    - Also, even if you know how to recruit, you will have to go through the troublesome process of filling out specific forms of application and sending an e-mail to the president.
    - With Club4U, users can easily find interested club and know how to apply in our well-organized service. And they can immediately apply the club through our integrated system.

2. CampusPick
    - Since Campuspick aims intercollegiate clubs, there is little information with clubs in SNU.
Club4U have detail information especially about SNU clubs, so we can target SNU students.


* Other differences

  - Club4U shows Acceptance Rate for each clubs
  - Club4U provides announcement for the club maker when target number of joiner is gathered.

## 4. User Stories

### 1. Sign Up
* Actors
  - All users
* Precondition
  - User is not logged in
* Trigger
  - User clicks on the "Sign Up" button
* Scenario
  - User fills out "Username", "E-mail", "Password", "Password Confirmation", "Department", "Major", "Grade", "Available Semester"
  - User selects interest category
  - User clicks 'confirm' button to complete sign up. Then user can show alert message "Sign up Success"
* Exception
  - User does not fill all essential blanks and click 'confirm' button
* Acceptance Test
```
Given user are in any page with 'Sign up' button
When user click 'Sign up' button
Then user should redirect to sign up page

Given user does not fill all essential blanks
When user try to click 'confirm' button
Then the button is not working

Given user fill all essential blanks
When user click 'confirm' button
Then user should see 'Sign up Complete' alert and redirect to main page
```

### 2. Log In
* Actors
  - All users
* Precondition
  - User who registered Club 4 U and are not logged in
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
Then user should see 'Wrong ID or Password' massage

Given filled ID and password are valid
When user click 'Sign In' button
Then user success log in with no alert
```

### 3. View Club List
* Actors
  - Joiners : users who want to join a new club
* Precondition
  - User is signed up and logged in
* Trigger
  - User moved to club list page
* Scenario
  - On the screen, there are recommended club tab buttons, categorized club tab buttons, and a list of club cards on the screen. Initially, the recommended clubs tab is activated.
  - When clicking ‘recommended club tab buttons’, the recommended clubs tab is activated, and when clicking ‘categorized club tab buttons’, then the categorized clubs tab is activated.
  - On the recommended clubs tab, in order of high recommendation, the club lists are shown in club card shape. On the categorized clubs tab, category selection buttons are shown (with default category is selected), and by the selection, sorted club lists by category is shown in club card shape. Each club card includes club’s title, photo(poster), and slogan.
  - If user changes a category while the categorized clubs tab is active, the club list is rearranged to match the newly selected category. (category : music, arts, athletics, or clubs that user gave ‘like’, user’s college’s club, club in time user can be active.)
* Acceptance Test
```
Given(common) authorized user, club list page
When navigating to the club list page
Then buttons, card list present on the screen. activate the recommended club tab first.

When clicking the recommended club tab button, or right after navigating to the page
Then show club card list sorted by recommendation.

When clicking the categorized club tab button, or change category on category selection button
Then category selection button present on the screen. show lists of club which is in category that user selects.

Whenever
Then each club card has a name, photo and slogan.
```


### 4. View Detail Club Advertisement
* Actors
  - Joiners : users who want to join a new club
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

### 5. Apply Club
* Actors
  - Joiners : users who want to join a new club
* Precondition
  - User should be logged in and watching club detail modal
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

### 6. View My Page
* Actors
  - All users
* Precondition
  - User should be logged in
* Trigger
  - User clicks 'My Page' button
* Scenario
  - User clicks 'My Page' button.
  - Page redirect my page.
  - My Page shows user information (name, email, interest) Like Tab, Application state Tab, My Article Tab and Manage Tab.
* Exception
* Acceptance Test
```
when user click 'My Page' button
Then page redirect to My Page and user can see user information,
Like Tab, Application state Tab, and Manage Tab.

Given user is in My Page
When user click Like Tab
Then user should see club cards which user clicked 'Like' button

Given user is in My Page
When user click My Article Tab
Then user should see their articles

Given user is in My Page
When user click Application state Tab
Then user should see acceptance rate, application of applied clubs

Given user is in My Page
When user click Manager Tab
Then user should see applicant and their application of their club as manager
```

### 7. Manage Club Information
* Actors
  - Managers : users who manages a club
* Precondition
  - User should be logged in and have their own club.
  - User is in Manager Tab in My Page.
* Trigger
  - User clicks club name which in Manager Tab.
* Scenario
  - User clicks club name in Manager Tab.
  - Page redirect club manage page. It has forms to edit club's name, poster, tag.
  - Page also has Config Application from button, Show Applicant, Save button.
* Exception
  - Name, tag blank are empty and user click save button.
* Acceptance Test
```
Given user is in Manager Tab of My Page
When user click specific club name
Then page should redirect to club manage page

Given user is in club manage page
When user click 'Show Applicant' button
Then user should see list of applicants and 'Show application' button.

Given user does not fill blanks of name, tag of club
When user click 'Save' button
Then user should see alert with information about omitted blanks

Given user fills blanks of name, tag of club
When user click 'Save' button
Then user should see alert 'Saved!' and page redirect Manage Tab in My Page
```

### 8. Manage Club Application form
* Actors
  - Managers : users who manages a club
* Precondition
  - There exists at least one club that the user is managing
* Trigger
  -  User clicks 'the application form setting button' on the application management page.
* Scenario
  - The application form setting pop-up is opened.
  - The previous application form is displayed on the pop-up and Save button exists. (Default value when first setting application form)
  - By pressing the + button, user can add a new item to the application form. The entry is one of [Text, Photo, Voice, Video, File].
  - User can change the order of each item by dragging and dropping.
  - If user clicks Save button, the edited form is saved and the pop-up is closed.
* Acceptance Test
```
Given application form of the club exists
When after the application form feature is activated
Then load existing application form

Given edited application form is empty
When user clicks save button
Then the user should see alert with 'You must set at least one entry.' and the pop-up remains.
```

### 9. View detailed application
* Actors
  - Managers : users who manages a club
* Precondition
  - There exists at least one application submitted to the club
* Trigger
  -  Detailed application view pop-up is opened by user clicking on application in application list
* Scenario
  - On the screen, there are an application form of the club, Pass button and Fail button.
  - The application form is identical with which manager set before (in Feature 8).
  - After the user clicks the Pass button or Fail button, the result is reflected to our service and the view pop-up is closed.
* Exception
  - The application submitted does not correspond to the application form.
* Acceptance Test
```
Given at least one application submitted to the club exists
When the user clicks any button
Then the pop-up is closed

Given the application submitted does not correspond to the application form
When the pop-up is opened
Then the user should see alert pop-up with 'Old application: Form does not match.' and the pop-up is closed.
```

### 10. Register an existing club
* Actors
  - Manager : users who manages a club
* Precondition
  - User should be logged in, the club must be already exists in real world (not in our service)
* Trigger
  -  the user clicks ‘Register’ button in Club List page
* Scenario
  - Register pop-up is opened, In the pop-up, there are input box of title, tag and content. Also there are Confirm button.
  - The user fills in all inputs.
  - When the user clicks Confirm button, then the club’s information is registered in our service and the pop-up is closed.
* Exception
  - The User does not fill in at least one of the input boxes
* Acceptance Test
```
Given the user fills in all input boxes
When the user clicks the Confirm button
Then the pop-up is closed and the information of registered club is exists in club list page.

Given user does not fill at least one of input boxes
When user click 'confirm' button
Then user should see alert with information about omitted input box
```

### 11. Create new article in Board for new club
* Actors
  - Makers : users who want to gather people to make a new club
* Precondition
  - User should be logged in and are in board page
* Trigger
  - User clicks ‘create article’ button
* Scenario
  - User clicks ‘create article’ button
  - Page redirect create article page
  - User fills out title, content, tag, target number of joiner
  - When user clicks ‘confirm’ button, then page redirect to board page
* Exception
  - User does not fill all essential blanks and clicks ‘confirm’ button
* Acceptance Test
```
Given user is in board for new club page
When user clicks ‘Create Article’ button
Then page redirect create article page

Given user does not fill all essential blanks
When user clicks ‘confirm’ button
Then user should see alert with information about omitted blanks

Given user fills all essential blanks
When user clicks ‘confirm’ button
Then page redirect to board page and user should see new article
```

## 5. Future Iteration

Below are additional features to implement in future iteration:

  - User should confirm their e-mail with SNU mail.
  - User can temporary save their application
  - Club manager can edit application form of their club only when it's application period

## 6. User Interface Requirements

![mockup](https://user-images.githubusercontent.com/44594966/66251393-a3231800-e78a-11e9-8c8d-5db98daf4b2f.png)

ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ  
*__Document Revision History>__*
* _Rev. 1.0 ㅡ 2019-10-05 ㅡ initial version_
* _Rev. 1.1 ㅡ 2019-11-02 ㅡ modified in sprint3_