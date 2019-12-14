# 1. System Architecture

![system_architecture](https://user-images.githubusercontent.com/40143716/67138647-9e2d9080-f281-11e9-9ae7-4582930877f3.png)

The above architecture is the entire system represented by MVC model. View represents frontend(React/Redux), Model represents DB and backend server(Django), and Controller represents communicator of View and Model(axios in this case). 

User can see View, and do some actions by clicking or typing. Then, View responds to user's actions by rendering updated components (of course, some tasks in controller and model may exist.) Controller transfers View's requests to Model side. 

The detail description of each will be covered below.

## 1) Model

Below are our model's relational schema diagram. Our backend server - implemented in Django - receives REST api requests from the controller, handles the DB that has this schema, and finally responds with appropriate http resopnse.

![model-mid](https://user-images.githubusercontent.com/46472293/70688156-60367100-1cf4-11ea-9a43-f9b8b304fa28.png)


## 2) View
This is user interface for view design.

![view_sprint6](https://user-images.githubusercontent.com/44594966/70844638-7d4f7900-1e87-11ea-891f-d47d0e823a11.png)

1. Header
- Display ‘Club’ button, ‘Somoim’ button, and User related feature.
- If a user clicks ‘Club’ button, navigate to Club Main Page.
- If the user clicks ‘Somoim’ button, navigate to Somoim Main Page.
- If the user clicks ‘MyPage’ button, navigate to MyPage.
- If the user clicks ‘Sign In’ button, user can see login modal.
- If the user clicks ‘Sign Out’ button, user can sign out.
- If the user clicks ‘Sign Up’ button, go to sign up page.
- Every Page have header on top.

2. Club Main Page (/club)
- Display card list of recommend clubs, and card list of clubs filtered by 7 categories.
- Has Club Search bar on top. User can search for any clubs existing.
- If a user clicks club card, corresponding Club Detail Modal (modal 3) appears.
- If the user clicks ‘I can’t find my club’ link, Club Register Modal (modal 5) appears.

3. Club Detail Modal
- Show name, poster, tag, description, and all other informations about club.
- If a user clicks ‘Like’ button, increases like number.
- If the user clicks ‘Apply’ button, user can apply club.

4. Club Register Modal
- Let a user register a new club.
- If the user clicks ‘Upload’ button, user can upload image.
- If the user clicks ‘Register’ button, closes modal.

5. Somoim Main Page (/somoim)
- Display card list of recommend somoims, and card list of somoims filtered by 7 categories.
- Has Somoim search bar on top. User can search for any somoims existing.
- If a user clicks somoim card, corresponding Somoim Detail Modal (modal 6) appears.
- If the user clicks ‘+’ button, Somoim Create Modal (modal 7) appears.

6. Somoim Detail Modal
- Show name, graph of join status, tag, and description about somoim.
- If a user clicks ‘Like’ button, increases like number.
- If the user clicks ‘Join’ button, user 
    - (same for somoim)can join somoim and join number increases.

7. Somoim Create Modal
- Let a user create a new somoim.
- If the user check qualification checkbox, user can set qualification of somoim.
- If the user clicks ‘Confirm’ button, closes modal.

8. MyPage
- Has 7 tabs: 1 for User's information, 3 for Club and Somoim each.
- Can check and modify
    - user's information on 'MyInfo' tab.
    - user's managing clubs on 'Manage Club' tab.
      - Redirect to 'Club Manage Page' by clicking the 'Unlike' button.
    - user's liking clubs on 'Like Club' tab.
      - Can unlike each club by clicking the 'Unlike' button.
    - user's applying clubs on 'Apply Club' tab. 
      - Can modify application by clicking the 'modify' button.
    - (above 3 are same for somoim except application related things)

9. Club Manage Page
- Has 3 tabs: Club information tab, Application form tab, Applicant list tab.
- Club information tab:
  - Can check and modify club's information which is showed in ClubDetail and ClubCard.
- Application form tab:
  - Can check and modify club's own application form.
  - Manager can freely add various type's of new forms and change their order by dragging.
- Applicant list tab:
  - Can check applicant for the club and view their application.

10. Sign Up Page
- Let a user create a new account.
- User should check at least interest in interest checkbox.
- If the user clicks ‘Sign up’ button, go to club main page.

11. Login Modal
- Let a user sign in.
- User should type one's email and password.
- If the user clicks 'Login' button, closes modal.

## 3) Controller

Controller in our system is axios libary that sends REST requests to the Model side, get response from it, and then returns it to the View side in a proper format.

# 2. Design Details

## 1) Frontend Design

### (1) Frontend Components
This is frontend containers, components, and reducers. There are attributes and methods in each box.

![frontend_component_sprint_6](https://user-images.githubusercontent.com/44594966/70844639-7d4f7900-1e87-11ea-9f00-91385aec539a.png)

### (2) Frontend Algorithms


#### Header Components

1) Header
* Not Logged In state
  - onClickSignInButton()
    - pop up Login Modal
  - onClickSignUpButton()
    - navigate to SignUp component
  - onClickMainPageButton()
    - redirect to ClubMain page
  - onClickSomoimButton()
    - redirect to SomoimMain page
* Logged In state
  - onClickSignOutButton()
    - sign out and render Not Logged In state
    - internal interface : user - sign_out
  - onClickMyPageButton()
    - redirect to MyPage
  - onClickMainPageButton()
    - redirect to ClubMain page
  - onClickSomoimButton()
    - redirect to SomoimMain page

2) SignUp
  - onClickConfirmButton()
    - post new login information in backend, and redirect to ClubMain
    - internal interface : user - sign_up

#### Club Components

1) ClubMain
  - getClubList():
    - fetch all club list
  - getRecommendedClubList():
    - fetch recommended club list
  - onClickClubRegisterButton()
    - performed when user click ClubRegisterButton
    - navigate to ClubRegister component

2) ClubCard
  - onClickCard()
    - pop up ClubDetail Modal
    - internal interface : club - get_club_by_id

3) ClubDetail
  - onClickLikeButton()
    - increase Like quantity in ClubCard and ClubDetail
    - Like button will toggled into 'Unlike'
  - onClickApplyButton()
    - update all backends related to applying club and close modal
  - onClickTag()
    - Search Clubs which have corresponding tag
    - Redirect to ClubTagSearchPage

4) ClubRegister
  - onClickUploadPicture()
    - upload Authorization picture with Filesystem API
  - onClickRegisterButton()
    - user can see alert message 'Register Success. Administer will examine and post your club'.
    - close modal
    - internal interface : club - post_club

#### Somoim Components

1) SomoimMain
  - getSomoimList()
    - fetch all somoim list
  - getRecommendedSomoimList()
    - fetch recommended somoim list
  - onClickSomiomCreateButton()
    - performed when user click SomoimCreateButton
    - navigate to SomoimCreate component

2) SomoimCard
  - onClickCard()
    - pop up SomoimDetail Modal
    - internal interface : somoim - get_somoim_by_id

3) SomoimDetail
  - onClickLikeButton()
    - increase Like quantity in SomoimCard and SomoimDetail
    - Like button will toggled into 'Unlike'
  - onClickJoinButton()
    - update all backends related to joining somoim and close modal
    - increase number of joiner in SomoimCard and SomoimDetail
  - onClickTag()
    - Search Somoims which have corresponding tag
    - Redirect to SomoimTagSearchPage

4) SomoimCreate
  - onClickConfirmButton()
    - create new somoim and close modal
    - user can see SomoimCard and SomoimDetail in SomoimMain page
    - internal interface : somoim - post_somoim


#### MyPage Components

1) MyPage
  - getManagingClubs()
    - fetch user's managing clubs
  - getLikedClubs()
    - fetch user's liked clubs
  - getAppliedClubs()
    - fetch user's applied clubs
  - getManagingSomoims()
    - fetch user's managing somoims
  - getLikedSomoims()
    - fetch user's liked somoims
  - getJoinedSomoims()
    - fetch user's joined somoims

2) SelfInfoTab
  - onClickConfirmButton()
    - update user's new information
    - internal interface : user - put_user_information

3) AppliedClubTab / JoinedSomoimTab / LikedClubTab / LikedSomoimTab / ManagingSomoimTab

4) ManagingClubTab
  - onClickManagingClub()
    - Redirect to ClubManageMain Page

#### Club Manage Components

1) ClubManageMain
  - getClubByID(id)
    - fetch specific club's information by ID

2) ClubInfoTab
  - putClubInformation(clubinfo)
    - update club's new information
  - postClubPoster(poster_files)
    - update club's file data
  - onClickTagExtractButton()
    - Extract tag from description
    - internal interface : tag - get_extracted_tag

3) ApplicationFormTab
  - getApplicationFormByID(id)
    - fetch application form data for the club by ID
  - putApplicationFormByID(id,form)
    - update application form data for the club

4) ApplicantTab
  - getUserList()
    - fetch all user's public information
  - getApplicationList()
    - fetch application list's for the club


#### Reducers
1) user
  - signIn
    - update login state from false to true
  - signOut
    - update login state from true to false
  - signUp
    - add new user’s information
  - getLoginInfo
    - return user’s information with specific id
  - putUserInformation
    - update user’s information with specific id
  - getManagingClubs
    - fetch user's managing club list
  - getLikedClubs
    - fetch user's liked club list
  - getAppliedClubs
    - fetch user's applied club list
  - getManagingSomoims
    - fetch user's managing somoim list
  - getLikedSomoims
    - fetch user's liked somoim list
  - getJoinedSomoims
    - fetch user's joined somoim list
  - addLikedClub
    - put a club to user's like club list
  - addAppliedClub
    - put a club to user's applied club list
  - addManagingSomoim
    - put a somoim to user's manaing somoim list
  - addLikedSomoim
    - put a somoim to user's like somoim list
  - addJoinedSomoim
    - put a club to user's joined somoim list

2) club
  - getClubList
    - return all club informations by list
  - getClubByID
    - return club information with specific id
  - putClubInformation
    - update club's information
  - postClubPoster
    - upload club's poster image data
  - getApplicationList
    - fetch all applications for the club
  - getApplicationByID
    - fetch a specific application for the club by ID
  - putApplicationByID
    - update a specific application for the club by ID
  - getApplicationFormByID
    - fetch default application form of the club by ID
  - putApplicationFormByID
    - update default application form of the club by ID
  - addClubHitCount
    - update club's hit count


3) somoim
  - getSomoimList
    - return all somoim informations by list
  - postSomoim
    - post new somoim into backend
  - addSomoimHitCount
    - update somoim's hit count

4) category
  - getCategoryList
    - return all categories

5) category
  - getTagList
    - return all tags
  - getExtractedTag
    - return tags that extracted

6) dept
  - getDeptList
    - return all departments

7) major
  - getMajorList
    - return all majors

### (3) Frontend Relations
This is relations between components.

![frontend_component_relation_sprint6](https://user-images.githubusercontent.com/44594966/70844640-7d4f7900-1e87-11ea-8d34-2bf4697306af.png)

This is relations between reducers and components.

![front_service_sprint6](https://user-images.githubusercontent.com/44594966/70844684-0c5c9100-1e88-11ea-96d7-00cd15e15963.png)

## 2) Backend Design

Below are API endpoints for our application:

| Model      | API              | GET            | POST           | PUT            | DELETE         | PATCH          |
|------------|------------------|----------------|----------------|----------------|----------------|----------------|
| User       | /user/signup/    | x | register a new user | x | x | x |
|            | /user/signin/     | x | set a user's status to logged-in | x | x | x |
|            | /user/signout/    | x | set a user's status to logged-out | x | x | x |
|            | /user/logininfo/    | get a user's log-in status | x | x | x | x |
|            | /user/info/    | x | x | modify a user's information | x | x |
| User, Club | /user/:id/club/manage/    | get user's managing clubs | x | x | x | x |
|            | /user/:id/club/like/    | get user's liking clubs | x | add a club to user's liking club lists | x | x |
|            | /user/:id/club/apply/    | get user's applied clubs | x | add a club to user's applied club lists | x | x |
|            | /user/:id/club/recommend/    | get recommended clubs for user | x | x | x | x |
|User, Somoim| /user/:id/somoim/manage/    | get user's managing somoims | x | x | x | x |
|            | /user/:id/somoim/like/    | get user's liking somoims | x | add a somoim to user's liking somoim list | x | x |
|            | /user/:id/somoim/join/    | get user's joined somoims | x | add a somoim to user's joined somoim list | x | x |
|            | /user/:id/somoim/recommend/    | get recommended somoims for user | x | x | x | x |
| Club       | /club/:id/        | get a specific club's information | modify club's information | x | x | x |
|            | /club/list/       | get all club's information | x | x | x | x |
|            | /club/:id/hits/       | x | x | increase club's hit count | x | x |
|            | /club/:id/application/       | get specific user's applcation data | upload application's file data | modify application data for a specific user | x | x |
|            | /club/:id/application/form/       | get club's default applcation form data | x | modify application data for a specific user | x | x |
|            | /club/:id/application/list/       | get all application's for club | x | x | x | x |
| Somoim     | /somoim/:id/      | get a specific somoim's information | x | x | x | x |
|            | /somoim/list/     | get all somoim's information | x | x | x | x |
|            | /somoim/:id/hits/       | x | x | increase somoim's hit count | x | x |
| Category   | /category/list/   | get all category's information | x | x | x | x |
| Department | /dept/list/ | get all department's information | x | x | x | x |
| Major      | /major/list/      | get all major's information | x | x | x | x |
| Tag      | /tag/list/      | get all tag's information | x | x | x | x |

# 3. Implementation Plan

Features that must be implemented are separated in a few of main categories (e.g, Club / Somoim / MyPage / ML feature / ...). Each of our team member will be responsible for one of these main categories of features in every sprint. The given part of each member is rotated for every sprint, since we want to make our all team members to deeply understand our overall implementation and the system architecture.

| Feature     | Tasks                            | Difficulties | Time(Days) | Sprints | Assignee | Challenge |
|-------------|----------------------------------|--------------|------------|---------|----------|-----------|
| Header      | Make Header                      | 1            | 1          | 3       | 강호찬   |           |
| Header   | Implement Account related functions | 1            | 1          | 3       | 강호찬   |           |
| Club   | Display Club Card                | 1            | 1          | 3       | 김도현   |           |
| Club    | Make Club Detail Modal           | 1            | 1          | 3       | 김도현   |           |
| Club    | Register Club                    | 2            | 1          | 3       | 한종우   |           |
| Somoim  | Display Somoim Card              | 1            | 1          | 3       | 김지훈   |           |
| Somoim  | Make Somoim Detail Modal         | 1            | 1          | 3       | 김지훈   |           |
| Somoim  | Create Somoim                    | 2            | 1          | 3       | 한종우   |           |
| (Setting) | Make backend skeleton code   | 2  | 1 | 4  | 한종우 | MySQL |
| Club, Somoim | Connect Club, Somoim main page with backend   | 2  | 1 | 4  | 김도현 |  |
| Club, Somoim | Connect Club, Somoim detail modal with backend   | 2  | 1 | 4  | 강호찬 |  |
| MyPage | Make MyPage and all tabs of it   | 2  | 1 | 4  | 김지훈 |  |
| Tag | Extract tag from club description    | 3  | 1 | 5  | 김도현 | KR-wordrank |
| Tag | Add tag when edit club info/create somoim   | 1  | 1 | 5  | 한종우 |  |
| Manage | Make Club Manage page  | 2  | 1 | 5  | 한종우 |  |
| (Refactoring) | Refactoring frontend codes for better layout and design | 2  | 1 | 5  | 강호찬 |  |
| Recommendation | Recommend club/somoim by user’s interest  | 1  | 1 | 5  | 김지훈 |  |
| Application | Implement all features related to Application | 3  | 1 | 5  | 김지훈 |  |
| Tag | Extract tag from poster image | 3  | 1 | 6  | 김도현 | Computer vision API |
| Recommendation | Revise recommendation algorithm | 3  | 1 | 6  | 강호찬 | collaborate filter |
| (Optimizing) | Optimize backend code mainly by caching | 2  | 1 | 6  | 김지훈 | Redis |
| (Making Data) | Prepare demo-data for final poster session | 2  | 1 | 6  | 한종우 |  |


# 4. Testing Plan

## 1) Unit Testing
Frontend and backend will be tested. Frontend is implemented by React, and backend is implemented by Django.

- Unit test for react codes is executed by Jest and Enzyme. We will use mocks and spies for test efficiency.
- Unit test for django codes is executed by Python Unit Test. By using ```django.test.TestCase``` module, we make fake isolated database for each tests.

We aim to keep coverage above 90% in any case.

## 2) Load Testing
Performance of backend server will be tested by using 'Locust' library. 
We aim to optimize backend server's performance gradually. Load testing by Locust is the way we measure it when every time we try to optimize the server. Our goal is that our server could accommodate a sufficient number of users, with reasonable response rate and time.

ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ  
*__Document Revision History>__*
* _Rev. 1.0 ㅡ 2019-10-19 ㅡ initial version_
* _Rev. 1.1 ㅡ 2019-11-02 ㅡ modified in sprint3_
* _Rev. 1.11 ㅡ 2019-11-06 ㅡ view design updated in sprint4_
* _Rev. 1.2 ㅡ 2019-12-14 ㅡ model / view / frontend component design updated in sprint6