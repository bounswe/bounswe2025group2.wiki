**Note:** You can reach my weekly efforts at the [bottom](https://github.com/bounswe/bounswe2025group2/wiki/Alperen-Akyol#weekly-efforts) of this page.

**Note 2:** You can reach my description about the external api that i have used at the [bottom](https://github.com/bounswe/bounswe2025group2/wiki/Alperen-Akyol#-quote-api-documentation) of this page.

## Regarding Me...

Hey, I am Alperen (a.k.a. *AipAkyol*), a junior CmpE undergrad in Bogazici University.

My main interest areas are **Game Development** and **Algorithms**.

My favorite programming language is **Java**:

```java
class Main {
    public static void main(String[] args) {
        System.out.println("Everyone loves Java!");
    }
}
```

## My summary in CS:

Programming Languages:

- Java
- Python
- C
- Svelte
- RISC-V and GNU Assembly

I have created many projects inside and outside of the class. You can check their repos from my [Github Profile](https://github.com/AipAkyol).

You can also check [my first web project](https://world-clock-sigma.vercel.app) that can be used for concurently checking the local time of the cities around the world.

## My hobbies 😄 :

- Gaming and Game Industry since my main goal is becoming a game developer one day :)
- Reading fiction books 📖 
- Watching Movies and TV Series, my favorite one is a German series called [Dark](https://www.imdb.com/title/tt5753856/)
- Playing football ⚽ 

## You can contact me from...

- E-mail: a-akyol@hotmail.com
- Github: [link](https://github.com/AipAkyol)
- LinkedIn: [link](https://www.linkedin.com/in/alperenakyol/)
- You can always find me around the CmpE building in the North Campus :)


## 📖 Quote API Documentation

### Overview
The Quotes API provides motivational quotes functionality for the GenFit application fetching motivational quotes from the [ZenQuotes API](https://zenquotes.io/), offering both random and daily quotes to authenticated users. The implementation consists of a Django model and corresponding API views.

### File Structure
- Model Definition: `/backend/genfit_django/api/models.py`
- API Views: `/backend/genfit_django/api/separate_views/quote_views.py`

### Model Structure

```python
class Quote(models.Model):
    text = models.TextField()
    author = models.CharField(max_length=100)
    fetched_at = models.DateTimeField(default=timezone.now)
    
    class Meta:
        ordering = ['-fetched_at']
    
    def __str__(self):
        return f'"{self.text}" - {self.author}'
```

The Quote model includes:

- `text` : The content of the quote (TextField)
- `author` : The name of the quote's author (CharField, max 100 characters)
- `fetched_at` : Timestamp of when the quote was fetched (DateTimeField)
- Automatic ordering by most recent quotes first
- String representation combining quote text and author

### API Endpoints
#### 1. Random Quote Endpoint

```python
@api_view(['GET'])
@permission_classes([IsAuthenticated])
def get_random_quote(request):
    quote = fetch_and_cache_quote()
    if quote:
        return Response({
            'text': quote.text,
            'author': quote.author
        })
```

- URL : `/api/quotes/random/`
- Method : GET
- Authentication : Required
- Caching : 15-second cache to prevent excessive API calls

#### 2. Daily Quote Endpoint

```python
@api_view(['GET'])
@permission_classes([IsAuthenticated])
def get_daily_quote(request):
    quote = fetch_daily_quote()
    if quote:
        return Response({
            'text': quote.text,
            'author': quote.author
        })
```

- URL : `/api/quotes/daily/`
- Method : GET
- Authentication : Required
- Caching : Cached for the entire day

### Helper Functions
#### 1. Random Quote Fetching

```python
def fetch_and_cache_quote():
    try:
        recent_quote = Quote.objects.filter(
            fetched_at__gte=timezone.now() - timedelta(seconds=15)
        ).first()
        
        if recent_quote:
            return recent_quote
        
        response = requests.get(f"{ZENQUOTES_API_URL}/random")
```

- Checks for quotes fetched in the last 15 seconds
- If none found, fetches new quote from ZenQuotes API
- Stores quote in database for caching
- Falls back to most recent quote if API call fails

#### 2. Daily Quote Fetching

```python
def fetch_daily_quote():
    try:
        today_start = timezone.now().replace(hour=0, minute=0, second=0, microsecond=0)
        daily_quote = Quote.objects.filter(fetched_at__gte=today_start).first()
```

- Checks for quotes fetched today
- If none found, fetches new daily quote from ZenQuotes API
- Stores quote in database for daily caching
- Falls back to most recent quote if API call fails

### Error Handling
- Returns 503 Service Unavailable if quote fetching fails
- Implements fallback mechanism to use cached quotes
- Gracefully handles API timeouts and connection issues

### Integration
The quotes API is integrated with the GenFit application to provide motivational content throughout the user experience, such as daily motivation on the main page.

## Weekly Efforts

<details>  
  <summary>Week 1 (13/02/25 - 20/02/25)</summary>  


| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Wiki Personal Page | Created a wiki page to introduce myself, the goal was to have familiarity with markdown. | 1 hours | Task | [#6](https://github.com/bounswe/bounswe2025group2/issues/6) |
| Create the GitHub Introduction page on the wiki | Created a wiki page to cover Introduction to Github info. | 3 hours | Task | [#18](https://github.com/bounswe/bounswe2025group2/issues/18) |
| Meeting 1 Moderation | Conducted and moderated the first meeting. We have decided that Güney will moderate the meetings until the first milestone since he has experience | 1 hours | Task | [Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-1) |
| Meeting 2 Notetaking | Tooks notes while the meeting conducts, then created the meeting 2 wiki page. | 90 minutes | Task | [Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-2) |
| **Issue Review:** _Create Labels_ | Reviewed the created labels for issues and gave feedback. | 10 minutes | Review | [#1](https://github.com/bounswe/bounswe2025group2/issues/1) |
| **Issue Review:** _Building a personal profile page on wiki_ | Reviewed Berkay's personal page and gave feedback. | 10 minutes | Review | [#8](https://github.com/bounswe/bounswe2025group2/issues/8) |
| **Issue Review:** _Constructing the Research part of the wiki and adding the documentation about 'Git'_ | Reviewed Berkay's research about Git and gave recommendations regarding improvements. | 30 minutes | Review | [#16](https://github.com/bounswe/bounswe2025group2/issues/16) |
| **Issue Review:** _Prepare a wiki page for "Fun Fact About Git/GitHub"_ | Reviewed Ahmets's research about fun facts regarding Git and Github. | 30 minutes | Review | [#22](https://github.com/bounswe/bounswe2025group2/issues/22) |

#### Attended meetings

- [Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-1)
- [Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-2)

</details>  

<details>  
  <summary>Week 2 (20/02/25 - 27/02/25)</summary>  

| Task  | Description | Duration  | Type of Work   | Issues |
|-------|------------|-----------|--------------|--------|
| Forum Requirements | I had decided and wrote a introductory forum requirements for the project chosen (12) by the team. | 3 hours | Task | [#35](https://github.com/bounswe/bounswe2025group2/issues/35) |
| Write Elicitation Questions Regarding Forum | I examined and wrote the elicitation questions regarding forum after writing requirements. | 20 minutes | Task | [Questions](https://github.com/bounswe/bounswe2025group2/discussions/28#discussioncomment-12323743) |
| **Issue Review:** _Login & Registration Requirements_ | Reviewed Ahmet's requitements regarding login and registration, gave feedback. | 20 minutes | Review | [#38](https://github.com/bounswe/bounswe2025group2/issues/38) |
| **Issue Review:** _Profile & Account Requirements_ | Reviewed Doran's requitements regarding profile and account, gave feedback. | 10 minutes | Review | [#30](https://github.com/bounswe/bounswe2025group2/issues/30) |
| **Issue Review:** _Constructing the Research part of the wiki and adding the documentation about 'Git'_ | Reviewed Berkay's research about Git and gave recommendations regarding improvements. | 30 minutes | Review | [#16](https://github.com/bounswe/bounswe2025group2/issues/16) |
| **Issue Review:** _Enhancing Wiki Main Page_ | Reviewed Ayhan's enchantements about wiki main page. | 10 minutes | Review | [#41](https://github.com/bounswe/bounswe2025group2/issues/41) |

#### Attended meetings

- [Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-3)
- [Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-4)

</details> 

<details>  
  <summary>Week 3 (27/02/25 - 06/03/25)</summary>  

| Task  | Description | Duration  | Type of Work   | Issues |
|-------|------------|-----------|--------------|--------|
| Glossary Update (Forum Requirements) | I updated the glossary with the terms that are used in forum requirements | 30 minutes | Task | [#42](https://github.com/bounswe/bounswe2025group2/issues/42) |
| Refinement of the Forum Requirements | I refined the Forum Requirements in the light of the Customary Meeting | 1 hour | Task | [#44](https://github.com/bounswe/bounswe2025group2/issues/44) |
| Adding the Notifications Tab to the Requirements | I added a new notifications tab to the requirements since the neediness of the seperate tab because of the increased wants on the notifications. | 3 hours | Feature | [#46](https://github.com/bounswe/bounswe2025group2/issues/46) |

#### Attended meetings

- [Meeting 5](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-5)
- [Meeting 6](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-6)
- [Customer Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Meeting-1)

</details>   

<details>  
  <summary>Week 4 (06/03/25 - 13/03/25)</summary>  

| Task  | Description | Duration  | Type of Work   | Issues |
|-------|------------|-----------|--------------|--------|
| Adding Acceptance Criteria Header to the Issue Template | I added an acceptance criteria header to the issue template since we have decided (in the meeting) having it will make our issues more defined. | 10 minutes | Task | [#52](https://github.com/bounswe/bounswe2025group2/issues/52) |
| Preparing Use Case Diagram about Goals | I will prepared a use case diagram about a user interacting with goal mechanism. | 4 hours | Feature | [#55](https://github.com/bounswe/bounswe2025group2/issues/55) |
| **Pull Request Created:** _Add user-goal-use-case-diagram.png_ | After creating the use case diagrams that are in png's, i have created a pull request to add these png's to the main branch. | 30 minutes | Pull Request | [#57](https://github.com/bounswe/bounswe2025group2/pull/57) |
| **Pull Request Reviewed:** _Added sequence diagrams about Goals_ | I reviewed and gave feedback about this PR regarding adding some png's that will be used on sequence diagrams. | 30 minutes | PR Review | [#58](https://github.com/bounswe/bounswe2025group2/pull/58) |
| **Issue Review:** _Preparing a Sequence Diagram for the Goal Mechanism_ | Reviewed Berkay's sequence diagram featuring the goal mechanism, gave feedback | 2 hours | Review | [#54](https://github.com/bounswe/bounswe2025group2/issues/54) |

#### Attended meetings

- [Meeting 7](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-7)

</details> 

<details>  
  <summary>Week 5 (13/03/25 - 20/03/25)</summary>  


| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Ensure name conventions for wiki titles are met | I ensured that all the names in the wiki follows a convention. | 30 minutes | Task | [#67](https://github.com/bounswe/bounswe2025group2/issues/67) |
| Add the weekly efforts of previous weeks | I added the weekly efforts of previous weeks to my personal page. | 1 hour | Feature | [#66](https://github.com/bounswe/bounswe2025group2/issues/66) |
| Meeting 8 Notetaking | Tooks notes while the meeting conducts, then created the meeting 2 wiki page. | 2 hours | Task | [Meeting 8](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-8) |
| **Issue Review:** _Creating the Main Wiki Page_ | Reviewed Berkay's recreation of the wiki main page, gave feedback | 20 minutes | Review | [#68](https://github.com/bounswe/bounswe2025group2/issues/68) |

#### Attended meetings

- [Meeting 8](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-8)

</details>  

<details>  
  <summary>Week 6 (20/03/25 - 27/03/25)</summary>  


| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Add Software Requirement Specification | I added Software Requirement Specification page to make requirements page more defined and structured. | 3 hours | Feature | [#80](https://github.com/bounswe/bounswe2025group2/issues/80) |

#### Attended meetings

- [Meeting 9](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-9:-20%E2%80%9003%E2%80%902025)

</details>  

<details>  
  <summary>Week 7 (27/03/25 - 03/04/25)</summary>  


| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Research Django | I researched Django for back-end development. | 2 hours | Task | [#99](https://github.com/bounswe/bounswe2025group2/issues/99) |

#### Attended meetings

- [Meeting 10](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-10:-27%E2%80%9003%E2%80%902025)

</details>  

<details>  
  <summary>Week 8 (03/04/25 - 10/04/25)</summary>  


**Ramadan Break** --- No job done

</details>  

We have decided to conduct our weekly meetings on saturdays from now on, so the weeks will start and end on saturdays as well for my weekly effort table.

<details>  
  <summary>Week 9 (10/04/25 - 19/04/25)</summary>  


| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Research Django | I continued my initial research on Django for back-end development. | 4 hours | Task | [#99](https://github.com/bounswe/bounswe2025group2/issues/99) |
| Set Up Notifications API | I set up the api regarding the notifications in the light of notifications [requirements.](https://github.com/bounswe/bounswe2025group2/wiki/Requirements#12-system-requirements) | 6 hours | Feature | [#110](https://github.com/bounswe/bounswe2025group2/issues/110) |
| **Pull Request Created:** _Back-end Notification system_ | After implementing the API for the notification system, i have created a pull request to merge it's branch to its parent branch. | 1 hour | Pull Request | [#112](https://github.com/bounswe/bounswe2025group2/pull/112) |
| **Issue Review:** _Add the Meeting 11 Notes_ | Reviewed Berkay's notes about the meeting, gave feedback | 20 minutes | Review | [#98](https://github.com/bounswe/bounswe2025group2/issues/98) |

#### Attended meetings


- [Meeting 11](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-11:-11%E2%80%9004%E2%80%902025)
- [Back-end Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1)

</details>  

<details>  
  <summary>Week 10 (19/04/25 - 26/04/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Add a pr template | I added a pr template as requested in the [meeting](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-12:-19%E2%80%9004%E2%80%902025#action-items) | 45 minutes | Feature | [#151](https://github.com/bounswe/bounswe2025group2/issues/151) |
| Set Up Profile API | I set up the api regarding the profile in the light of profile [requirements.](https://github.com/bounswe/bounswe2025group2/wiki/Requirements#11-user-requirements) | 7 hours | Task | [#147](https://github.com/bounswe/bounswe2025group2/issues/147) |
| **Pull Request Created:** _Create PULL_REQUEST_TEMPLATE.md_ | I have created a pull request for the pr template | 15 minutes | Pull Request | [#152](https://github.com/bounswe/bounswe2025group2/pull/152) |
| **Pull Request Created:** _Backend profile impl_ | After implementing the API for the profile, i have created a pull request to merge it's branch to its parent branch. | 1 hour | Pull Request | [#153](https://github.com/bounswe/bounswe2025group2/pull/153) |
| **Pull Request Reviewed:** _Goal endpoints added to the API_ | I reviewed and gave feedback about this PR regarding adding the goal mechanism api. | 1 hour | PR Review | [#149](https://github.com/bounswe/bounswe2025group2/pull/149) |
| **Issue Review:** _Backend meeting 2 notes_ | Reviewed Yusuf's notes about the meeting, gave feedback | 20 minutes | Review | [#131](https://github.com/bounswe/bounswe2025group2/issues/131) |
| **Issue Review:** _Create ER diagram_ | Reviewed Doran's er diagram and sql code regarding the class diagram, gave feedback | 30 minutes | Review | [#111](https://github.com/bounswe/bounswe2025group2/issues/111) |


#### Attended meetings

- [Meeting 12](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-12:-19%E2%80%9004%E2%80%902025)
- [Back-end Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-2)

</details>  

<details>  
  <summary>Week 11 (26/04/25 - 03/05/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Backend Vote Implementation | I implemented the voting mechanism that will be used inside the forum as decided in the main [issue](https://github.com/bounswe/bounswe2025group2/issues/165) of the forum implementation. | 7 hours | Task | [#166](https://github.com/bounswe/bounswe2025group2/issues/166) |
| Backend Forum Implementation | We implemented the forum features with Doran and Yusuf alltogether, by first implementing the seperate features alone, then merging all of them and testing together. | 5 hours | Feature | [#165](https://github.com/bounswe/bounswe2025group2/issues/165) |
| **Pull Request Created:** _Back end vote implementation for forum_ | I have created a pull request for the vote implementation for the forum that is merged with other forum features | 1 hour | Pull Request | [#170](https://github.com/bounswe/bounswe2025group2/pull/170) |
| **Pull Request Created:** _Backend Forum Implementation_ | I have created a pull request for merging the the forum features that we have implemented with Doran and Yusuf into main . | 3 hours | Pull Request | [#168](https://github.com/bounswe/bounswe2025group2/pull/168) |
| **Pull Request Reviewed:** _Backend Forum&Thread implementation for forum_ | I reviewed and gave feedback about this PR regarding adding the forum and thread implementation of Doran. | 1 hour | PR Review | [#171](https://github.com/bounswe/bounswe2025group2/pull/171) |
| **Issue Review:** _Forum and thread model implementation for forum_ | I reviewed and gave feedback about this issue regarding adding the forum and thread implementation of Doran. | 1 hour | Review | [#167](https://github.com/bounswe/bounswe2025group2/issues/167) |


#### Attended meetings

- [Meeting 13](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-13)
- [Back-end Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-3)

</details>  

<details>  
  <summary>Week 12 (03/05/25 - 10/05/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Meeting Notes for Back end meeting 4 | I summarized the back end meeting 4 in the [wiki page](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-4). | 45 minutes | Task | [#193](https://github.com/bounswe/bounswe2025group2/issues/193) |
| Learn and write an examplary unit test | I implemented a unit test about profile since we all required to implement one. | 3 hours | Feature | [#194](https://github.com/bounswe/bounswe2025group2/issues/194) |
| Containerize and research deployment options | Me and Berkay researched deployment options and containerization since the project is required to be deployed in cloud. | 12 hours | Feature | [#195](https://github.com/bounswe/bounswe2025group2/issues/195) |
| **Pull Request Created:** _profile overhaul and testing added_ | I have created a pull request for profile unit test, test automation, and some profile changes | 2 hours | Pull Request | [#216](https://github.com/bounswe/bounswe2025group2/pull/216) |
| **Pull Request Created:** _Containerization deployment_ | I have created a pull request for containerization that will be used to deploy the project in the cloud using docker compose and digitalocean | 3 hours | Pull Request | [#210](https://github.com/bounswe/bounswe2025group2/pull/210) |
| **Issue Review:** _Add Meeting 14 Notes_ | Reviewed Berkays's notes about the meeting, gave feedback | 20 minutes | Review | [#190](https://github.com/bounswe/bounswe2025group2/issues/190) |


#### Attended meetings

- [Meeting 14](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-14:-06%E2%80%9005%E2%80%902025)
- [Back-end Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-4)

</details>  

<details>  
  <summary>Week 13 (10/05/25 - 17/05/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
| Meeting 16 Moderation and Notetaking | Conducted, note-taked, and moderated the last meeting. We have talked about the last day of the implementation and splitted works to everyone | 2 hours | Meeting | [Meeting 16](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-16-Notes) |
| External API for motivational quotes | I used an external api called zenquotes that is used on getting motivational quotes and write endpoints for it. Also wrote front end for it | 4 hours | Feature | [#220](https://github.com/bounswe/bounswe2025group2/issues/220) |
| docker compose improvement | I added a documentation on how to run the docker compose, and also change the population file to have real names, and change its prints to not to show while docker composing. | 2 hours | Task | [#228](https://github.com/bounswe/bounswe2025group2/issues/228) |
| Notifications connections | As back end team we made sure that the notifications are working correctly in the models we have implemented. | 3 hours | Task | [#229](https://github.com/bounswe/bounswe2025group2/issues/229) |
| notifications for votes | I inserted the notif system to the votes using signals, also changed the populate-db since now notifs are automatic. | 3 hours | Task | [#239](https://github.com/bounswe/bounswe2025group2/issues/239) |
| Fix forums are missing in some occations | I fixed the missing forums bug by inserting a location hook. | 4 hours | Bug | [#262](https://github.com/bounswe/bounswe2025group2/issues/262) |
| Fix old comments stay on threads | I fixed the old comments staying on new threads by modifying the query key. | 1 hour | Bug | [#270](https://github.com/bounswe/bounswe2025group2/issues/270) |
| Vote status 404 on Forum | I investigated this bug and fixed the back end problems and identifed non-bug 404's. | 3 hours | Bug | [#250](https://github.com/bounswe/bounswe2025group2/issues/250) |
| Requirements Overhaul | Yusuf and I changed the req's to make them parallel with current implementation. | 3 hours | Task | [#274](https://github.com/bounswe/bounswe2025group2/issues/274) |
| Document the external zenquotes api on my main page | I documented my external api on my personal wiki [page](https://github.com/bounswe/bounswe2025group2/wiki/Alperen-Akyol). | 1 hour | Task | [#275](https://github.com/bounswe/bounswe2025group2/issues/275) |
| Emphasize communication plan on wiki main page | I reworked on the comm plan on the wiki main [page](https://github.com/bounswe/bounswe2025group2/wiki#communication-plan). | 30 minutes | Task | [#271](https://github.com/bounswe/bounswe2025group2/issues/271) |
| Add delete to forum | Ahmet and I added delete vote functionality to the forum. | 1 hour | Feature | [#278](https://github.com/bounswe/bounswe2025group2/issues/278) |
| **Pull Request Created:** _Ext api zenquotes_ | I have created a pull request for the external api that i have used. | 1 hour | Pull Request | [#223](https://github.com/bounswe/bounswe2025group2/pull/223) |
| **Pull Request Created:** _Dockercomp doc population fixes_ | I have created a pull request for the fixes regarding docker compose. | 2 hours | Pull Request | [#237](https://github.com/bounswe/bounswe2025group2/pull/237) |
| **Pull Request Created:** _Added notification for votes, deleted manula notif creation in db pop..._ | I have created a pull request for the notifications integration in votes and db populate overhaul. | 2 hours | Pull Request | [#241](https://github.com/bounswe/bounswe2025group2/pull/241) |
| **Pull Request Reviewed:** _Unit tests for login added_ | I reviewed and gave feedback about this PR that adds unit tests for login. | 1 hour | PR Review | [#212](https://github.com/bounswe/bounswe2025group2/pull/212) |
| **Pull Request Reviewed:** _Ai tutor is added using external groq api_ | I reviewed and gave feedback about this PR that adds an well done ai chatbot to the chats page. | 2 hours | PR Review | [#215](https://github.com/bounswe/bounswe2025group2/pull/215) |
| **Pull Request Reviewed:** _added local hour fetching & some cleanups to web fronend_ | I reviewed and gave feedback about this PR that adds local hour component using an external ai. | 3 hours | PR Review | [#240](https://github.com/bounswe/bounswe2025group2/pull/240) |
| **Pull Request Reviewed:** _Downvote fix_ | I reviewed and gave feedback about this PR that fixes downvote interactivity in the forum. | 1 hour | PR Review | [#266](https://github.com/bounswe/bounswe2025group2/pull/266) |
| **Pull Request Reviewed:** _added delete calls to api_ | I reviewed and gave feedback about this PR that add delete vote functionality to the forum. | 2 hours | PR Review | [#276](https://github.com/bounswe/bounswe2025group2/pull/276) |
| **Pull Request Reviewed:** _Home page fix_ | Reviewed this pull request regarding fixing home page such as adding non-static goals tab etc. | 1 hour | Review | [#283](https://github.com/bounswe/bounswe2025group2/pull/283) |
| **Issue Review:** _fix reg error on server_ | Reviewed this issue regarding fixing some bug that is in the server while registration | 2 hours | Review | [#218](https://github.com/bounswe/bounswe2025group2/issues/218) |
| **Issue Review:** _Notifications connections_ | Reviewed this issue regarding making sure that notifs are working correctly for all the aspets of the app | 1 hour | Review | [#229](https://github.com/bounswe/bounswe2025group2/issues/229) |
| **Issue Review:** _Fix ongoing problems in the goals page_ | Reviewed this issue regarding fixing goal issues such as adding progress | 30 minutes | Review | [#230](https://github.com/bounswe/bounswe2025group2/issues/230) |
| **Issue Review:** _Fix downvote not turning blue_ | Reviewed this issue regarding fixing downvote not turning blue when downvoting comments first time | 2 hours | Review | [#264](https://github.com/bounswe/bounswe2025group2/issues/264) |

#### Attended meetings

- [Meeting 15](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-15-Notes)
- [Meeting 16](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-16-Notes)

</details>  

> *“Here’s the thing kid, we don’t get to choose how we start in this life. Real greatness is what you do with the hand your dealt”*