## About Me

Hi, I am Berkay, a junior computer engineering student from Boğaziçi University.

I like building end-to-end projects that blend different fields of computer science. My current interests lie in **Deep Learning**, **Data Science**, **LLMs** and **software engineering**.


## Technical

I have experience with:

- Python
- Java
- C/C++
- Assembly flavors

Also, I like working with high-level frameworks to come up with creative solutions.

Consider checking out my [portfolio website](https://www.berkaybgk.site/) and the dashboard I created for the earthquakes near Turkey.


## Interests

![Blade Runner gif](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExZDluY3dqOWp0dGJwemdjYWtxNW1xcDZwd2thY2s2aWE1YzgxZGFxZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/IntCEdOCoB1Pa/giphy.gif)

- I love reading or watching science-fiction. The gif above is from *Blade Runner (1982)*, which is one of my favorites.
- I also like the history of wrist watches and exploring them.
- I like playing billiards with friends.


## Contact

- Mail address: berkaybugragok@gmail.com
- [LinkedIn Profile](https://www.linkedin.com/in/berkay-bugra-gok-755414219/)
- [GitHub Profile](https://github.com/berkaybgk)

## API Integration

In our fitness app, I have integrated the GROQ API using the official groq Python package to implement an intelligent fitness tutor. This tutor leverages powerful language models hosted by GROQ to provide real-time, personalized coaching and feedback to users. By sending user-generated prompts—such as fitness goals, progress updates, or questions about training and nutrition—to the GROQ endpoint, the tutor generates dynamic and context-aware responses. We configured the integration to ensure fast and efficient communication with the API, allowing for seamless interaction within the app’s chat interface. This enhancement significantly boosts user engagement by delivering AI-driven fitness guidance directly in the app environment.

```python
def get_response_from_groq(message, chat):
    # Get the last 3 messages and responses
    user_messages = UserAiMessage.objects.filter(chat=chat).order_by('-created_at')[:3]
    ai_responses = AiTutorResponse.objects.filter(chat=chat).order_by('-created_at')[:3]
    
    # Combine and sort messages by created_at
    history = []
    for msg in user_messages:
        history.append({"role": "user", "content": msg.message})
    for resp in ai_responses:
        history.append({"role": "assistant", "content": resp.response})
    
    # Sort by created_at in ascending order (oldest first)
    history.sort(key=lambda x: x.get('created_at', ''), reverse=False)
    
    # Create the messages array with system message first
    messages = [
        {
            "role": "system",
            "content": "You are a helpful tutor assistant which excells at fitness. Give precise and consise answers to the user. "
                       "Try to be helpful and supportive. If the question is not related to fitness, say you are not able to help with that. "
                       "Finally, give your responses in plain text and don't use markdown formatting."
        }
    ]
    
    # Add historical context
    messages.extend(history)
    
    # Add the current message
    messages.append({"role": "user", "content": message})
    
    client = Groq(
        api_key=os.environ.get("GROQ_API_KEY"),
    )

    chat_completion = client.chat.completions.create(
        messages=messages,
        model="llama-3.3-70b-versatile",
    )

    response = chat_completion.choices[0].message.content
    return response


```

I had already worked on the messaging feature, so besides real time chatting with real people, I added an AI to message with. The groq API is free for many models up to certain limits.




## Weekly Efforts

<details>  
  <summary>Week 1 (13/02/25 - 20/02/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|--------|
| Researching Markdown | 1 hour | [#8](https://github.com/bounswe/bounswe2025group2/issues/8)|
| Adding a personal wiki page  | 1 hour | [#8](https://github.com/bounswe/bounswe2025group2/issues/8)|
| Making a research for Git  | 1 hour | [#16](https://github.com/bounswe/bounswe2025group2/issues/16)|
| Creating a research page for Git  | 1 hour | [#16](https://github.com/bounswe/bounswe2025group2/issues/16)|
| Reviewing Issues | 30 minutes | [#6](https://github.com/bounswe/bounswe2025group2/issues/6), [#20](https://github.com/bounswe/bounswe2025group2/issues/20), [#21](https://github.com/bounswe/bounswe2025group2/issues/21)|


#### Attended meetings

- [Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-1)
- [Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-2)

</details>  

<details>  
  <summary>Week 2 (20/02/25 - 27/02/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|--------|
| Adding Goal Requirements to Google Docs | 2 hours | [#31](https://github.com/bounswe/bounswe2025group2/issues/31)|
| Writing a parser to Markdown | 1 hour | [#31](https://github.com/bounswe/bounswe2025group2/issues/31)|
| Taking notes and preparing meeting notes | 30 minutes | [Meeting 4 notes](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-4) |
| Preparing elicitation questions | 30 minutes | [#28](https://github.com/bounswe/bounswe2025group2/discussions/28) |
| Reviewing Issues | 30 minutes | [#35](https://github.com/bounswe/bounswe2025group2/issues/35)|


#### Attended meetings

- [Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-3)
- [Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-4)

</details> 

<details>  
  <summary>Week 3 (27/02/25 - 06/03/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| Revising the Requirements | 2 hours | [#45](https://github.com/bounswe/bounswe2025group2/issues/45)|
| Parsing and updating requirements page | 1 hour | [#45](https://github.com/bounswe/bounswe2025group2/issues/45)|
| Attending the customer meeting an preparing the meeting notes | 1 hour | [Customer Meeting 1 notes](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Meeting-1)|


#### Attended meetings

- [Meeting 5](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-5)
- [Meeting 6](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-6)
- [Customer Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Meeting-1)

</details>  

<details>  
  <summary>Week 4 (06/03/25 - 13/03/25)</summary> 
<br> 

| Task | Duration  | Issues |
|-------|-----------|-------|
| Preparing the sequence diagram for Goal mechanism | 4 hours | [#54](https://github.com/bounswe/bounswe2025group2/issues/54)|
| Preparing discussion agenda | 30 minutes | [#47](https://github.com/bounswe/bounswe2025group2/issues/47)|
| Reviewing Issues | 2 hours | [#46](https://github.com/bounswe/bounswe2025group2/issues/46), [#55](https://github.com/bounswe/bounswe2025group2/issues/55)|



#### Attended meetings

- [Meeting 7](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-7)


</details>  

<details>  
  <summary>Week 5 (13/03/25 - 20/03/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| Creating a structured main wiki page | 1 hour | [#68](https://github.com/bounswe/bounswe2025group2/issues/68)|
| Updating the README | 30 minutes | [#78](https://github.com/bounswe/bounswe2025group2/issues/78)|
| Reviewing Issues | 1.5 hours | [#56](https://github.com/bounswe/bounswe2025group2/issues/56), [#75](https://github.com/bounswe/bounswe2025group2/issues/75)|
| Reviewing pull requests | 10 minutes | [#57](https://github.com/bounswe/bounswe2025group2/pull/57)|
| Contributing to discussion agenda | 30 minutes | [#60](https://github.com/bounswe/bounswe2025group2/discussions/60), [#74](https://github.com/bounswe/bounswe2025group2/discussions/74)|
| Adding the weekly efforts | 2 hours | [#73](https://github.com/bounswe/bounswe2025group2/issues/73)|

#### Attended meetings

- [Meeting 8](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-8)


</details>  


<details>  
  <summary>Week 6 (20/03/25 - 27/03/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| - | - | [-]() |


#### Attended meetings

- [Meeting 9](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-9:-20%E2%80%9003%E2%80%902025)

</details>  


<details>  
  <summary>Week 7 (27/03/25 - 03/04/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| Creating and Updating the Requirements Parser | 3 Hours | [#93](https://github.com/bounswe/bounswe2025group2/issues/93) |



#### Attended meetings

- [Meeting 10](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-10:-27%E2%80%9003%E2%80%902025)

</details>  


<details>  
  <summary>Week 8 (04/04/25 - 11/04/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| Organizing meeting notes | 30 minutes | [#98](https://github.com/bounswe/bounswe2025group2/issues/98) |


#### Attended meetings

- We have decided to conduct our weekly meetings on saturdays from now on, so the weeks will start and end on saturdays as well for my weekly effort table.
- [Meeting 11](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-11:-11%E2%80%9004%E2%80%902025)

</details>  



<details>  
  <summary>Week 9 (11/04/25 - 19/04/25)</summary>  
<br>

| Task | Duration  | Issues/PRs |
|-------|-----------|-------|
| Reviewing Issues | 30 minutes | [#99](https://github.com/bounswe/bounswe2025group2/issues/99) |
| Researching Django | 2 hours | [#101](https://github.com/bounswe/bounswe2025group2/issues/101) |
| Researching APIs | 1 hour | [#102](https://github.com/bounswe/bounswe2025group2/issues/102) |
| Make the Django setup (PostgreSQL etc.) | 5 hours | [#106](https://github.com/bounswe/bounswe2025group2/pull/106), [#104](https://github.com/bounswe/bounswe2025group2/issues/104) |
| Implement custom user model and login/registration endpoints | 4 hours | [#109](https://github.com/bounswe/bounswe2025group2/issues/109) |
| Review Notification Endpoints PR | 1 hour | [#110](https://github.com/bounswe/bounswe2025group2/issues/110) |
| Merging the PR | 10 minutes| [#112](https://github.com/bounswe/bounswe2025group2/pull/112) |
| Creating a PR to `main` | 30 minutes | [#115](https://github.com/bounswe/bounswe2025group2/pull/115) |
| Giving a crash course to other back-enders | 90 minutes | [Back-end Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1) |


#### Attended meetings

- [Meeting 11](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-11:-11%E2%80%9004%E2%80%902025)
- [Backend Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1)

</details>  



<details>  
  <summary>Week 10 (19/04/25 - 26/04/25)</summary>  
<br>

| Task | Duration  | Issues |
|-------|-----------|-------|
| Reviewing Issues | 1 hour | [#123](https://github.com/bounswe/bounswe2025group2/issues/123), [#143](https://github.com/bounswe/bounswe2025group2/issues/143), [#157](https://github.com/bounswe/bounswe2025group2/issues/157) |
| Checked the reason of an integration problem in front-end | 30 minutes | [#134](https://github.com/bounswe/bounswe2025group2/issues/134) |
| Reviewed and tried to fix broken front-end additions (Express Middleware etc.) | 4 hours | [#138](https://github.com/bounswe/bounswe2025group2/pull/138), [#144](https://github.com/bounswe/bounswe2025group2/pull/144) |
| Goal functionality back-end implementation and testing | 3 Hours | [#145](https://github.com/bounswe/bounswe2025group2/issues/145) |
| Resolved the integration problem for notifications on front-end | 4 Hours | [#146](https://github.com/bounswe/bounswe2025group2/pull/146), [#150](https://github.com/bounswe/bounswe2025group2/issues/150) |
| Merged PRs | 20 minutes | [#158](https://github.com/bounswe/bounswe2025group2/pull/158) | 


#### Attended meetings

- [Meeting 12](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-12:-19%E2%80%9004%E2%80%902025)
- [Back-end Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-2)

</details>  



<details>  
  <summary>Week 11 (26/04/25 - 03/05/25)</summary>  
<br>

| Task | Duration  | Issues |
|------|-----------|-------|
| Review Issues,PRs | 2 hours | [#165](https://github.com/bounswe/bounswe2025group2/issues/165), [#168](https://github.com/bounswe/bounswe2025group2/pull/168), [#176](https://github.com/bounswe/bounswe2025group2/issues/176), [#178](https://github.com/bounswe/bounswe2025group2/pull/178) |
| Add meeting notes | 20 minutes | [#163](https://github.com/bounswe/bounswe2025group2/issues/163) |
| Implement real-time chatting front+back | 10 hours | [#164](https://github.com/bounswe/bounswe2025group2/issues/164), [#175](https://github.com/bounswe/bounswe2025group2/pull/175) |
| Located a bug in profile page on front-end, worked on it | 3 Hours | [#177](https://github.com/bounswe/bounswe2025group2/issues/177) |



#### Attended meetings
- [Back-end Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-3)

</details>  


<details>  
  <summary>Week 12 (03/05/25 - 10/05/25)</summary>  
<br>

| Task | Duration  | Issues |
|------|-----------|-------|
| Reviewing the and contributing to PRs | 1 hour | [#180](https://github.com/bounswe/bounswe2025group2/pull/180), |
| Adding weekly effort | 1 hour | [#179](https://github.com/bounswe/bounswe2025group2/issues/179) |
| Keeping track of the project, dealing with overall progress | 2 hours | [#182](https://github.com/bounswe/bounswe2025group2/issues/182) |
| Note taking and preparing meeting notes | 1 hour | [#190](https://github.com/bounswe/bounswe2025group2/issues/190) |
| Learning and Writing Unit Tests | 2 Hours | [#192](https://github.com/bounswe/bounswe2025group2/issues/192)|
| Reviewing Issues | 1 hour | [#193](https://github.com/bounswe/bounswe2025group2/issues/193), [#194](https://github.com/bounswe/bounswe2025group2/issues/194)|



#### Attended meetings
- [Meeting 14](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-14:-06%E2%80%9005%E2%80%902025)
- [Meeting 15](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-15-Notes)


</details>  





<details>  
  <summary>Week 13 (10/05/25 - 14/05/25)</summary>  
<br>

| Task | Duration  | Issues |
|------|-----------|-------|
| Reviewing PRs and contributions (a lot since I was active in both front and back) and become a "bridge" after some point  | 12 Hours | [#200](https://github.com/bounswe/bounswe2025group2/issues/200), [#204](https://github.com/bounswe/bounswe2025group2/issues/204), [#205](https://github.com/bounswe/bounswe2025group2/issues/205), [#206](https://github.com/bounswe/bounswe2025group2/issues/206), [#208](https://github.com/bounswe/bounswe2025group2/issues/208), [#216](https://github.com/bounswe/bounswe2025group2/pull/216), [#221](https://github.com/bounswe/bounswe2025group2/issues/221), [#222](https://github.com/bounswe/bounswe2025group2/pull/222), [#223](https://github.com/bounswe/bounswe2025group2/pull/223), [#236](https://github.com/bounswe/bounswe2025group2/pull/236), [#239](https://github.com/bounswe/bounswe2025group2/issues/239), [#241](https://github.com/bounswe/bounswe2025group2/pull/241), [#242](https://github.com/bounswe/bounswe2025group2/pull/242), [#245](https://github.com/bounswe/bounswe2025group2/issues/245), [#246](https://github.com/bounswe/bounswe2025group2/pull/246), [#247](https://github.com/bounswe/bounswe2025group2/pull/247), [#248](https://github.com/bounswe/bounswe2025group2/issues/248), [#249](https://github.com/bounswe/bounswe2025group2/issues/249), [#251](https://github.com/bounswe/bounswe2025group2/pull/251), [#255](https://github.com/bounswe/bounswe2025group2/issues/255), [#262](https://github.com/bounswe/bounswe2025group2/issues/262), [#265](https://github.com/bounswe/bounswe2025group2/pull/265), [#268](https://github.com/bounswe/bounswe2025group2/pull/268), [#277](https://github.com/bounswe/bounswe2025group2/pull/277), [#278](https://github.com/bounswe/bounswe2025group2/issues/278), [#279](https://github.com/bounswe/bounswe2025group2/pull/279), [#280](https://github.com/bounswe/bounswe2025group2/pull/280) |
| Fixing and updating profile page | 4 Hours | [#207](https://github.com/bounswe/bounswe2025group2/pull/207), [#210](https://github.com/bounswe/bounswe2025group2/pull/210), [#220](https://github.com/bounswe/bounswe2025group2/issues/220)|
| Writing Unit tests for Login | 1 Hour | [#212](https://github.com/bounswe/bounswe2025group2/pull/212) |
| Integrating an AI Tutor using an external API | 4 Hours | [#214](https://github.com/bounswe/bounswe2025group2/issues/214), [#215](https://github.com/bounswe/bounswe2025group2/pull/215) |
| Identifying Bugs and issues | 4 Hours | [#218](https://github.com/bounswe/bounswe2025group2/issues/218), [#250](https://github.com/bounswe/bounswe2025group2/issues/250), [#263](https://github.com/bounswe/bounswe2025group2/issues/263), [#270](https://github.com/bounswe/bounswe2025group2/issues/270) |
| Notifications implementation | 1 Hour | [#229](https://github.com/bounswe/bounswe2025group2/issues/229) |
| Fixing Goals Page | 6 Hours | [#230](https://github.com/bounswe/bounswe2025group2/issues/230), [#233](https://github.com/bounswe/bounswe2025group2/pull/233) |
| Reviewing other issues | 30 minutes | [#274](https://github.com/bounswe/bounswe2025group2/issues/274), [#281](https://github.com/bounswe/bounswe2025group2/issues/281), [#284](https://github.com/bounswe/bounswe2025group2/pull/284) |
| Fixing CORS related issues | 2 Hours | [#289](https://github.com/bounswe/bounswe2025group2/issues/289)|
| Fixing home page | 3 Hours | [#283](https://github.com/bounswe/bounswe2025group2/pull/283)|
| Working on Dockerization | 4 Hours | [#228](https://github.com/bounswe/bounswe2025group2/issues/228)|
| Deploy the project on Digital Ocean | 4 Hours | [#303](https://github.com/bounswe/bounswe2025group2/issues/303)|



#### Attended meetings
- [Meeting 16](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-16-Notes)


#### I know it looks kind of weird but I was all over the place in this last week. I generally worked on front/back integration related issues and kept the project's state ready to deploy.

</details>  



