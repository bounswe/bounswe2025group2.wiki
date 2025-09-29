<img src="https://github.com/doran2728/personal_files/blob/0d60a1c92d7a30b503214923f9bf5aa9c977a344/WhatsApp%20Image%202025-01-31%20at%2001.25.49-min.jpeg" alt="Doran Pamukçu" width="250"/>


# Hello, I'm Doran 👋

## About Me
- 🎓 Studying Computer Engineering in Bogazici University
- 💻 Interested in coding, open-source, and problem-solving

## Skills
- Python
- Java
- C
- Experience on training ML models

## Hobbies
- Fitness
- Tango Dancing
- Bouldering

## Connect With Me
[![GitHub](https://img.shields.io/badge/GitHub-Profile-blue?logo=github)](https://github.com/doran2728)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?logo=linkedin)](https://www.linkedin.com/in/doran-pamukçu-471293330/)

<details>
<summary><strong><big>The external api I have used for Cmpe 352</big></strong></summary>
          
## Using Nominatim Geocoding Service for Challenge Location Search

## Overview
The challenge search functionality uses OpenStreetMap's Nominatim service to convert location names into coordinates and calculate distances between locations. Here's a detailed breakdown of how it works.

## Geocoding Process

### 1. Location to Coordinates Conversion
```python
def geocode_location(query):
    url = "https://nominatim.openstreetmap.org/search"
    params = {
        "q": query,          # Location query string
        "format": "json",    # Response format
        "limit": 1,          # Only get the top result
    }
    headers = {
        "User-Agent": "ChallengeApp/1.0 (a.akdogan101@gmail.com)"  # Required by Nominatim
    }

    try:
        response = requests.get(url, params=params, headers=headers)
        response.raise_for_status()
        data = response.json()
        if data:
            return float(data[0]["lat"]), float(data[0]["lon"])
    except:
        return None, None
```

### 2. Distance Calculation
Once we have the coordinates, we use the Haversine formula to calculate the exact distance between two points on Earth:

```python
def calculate_distance(lat1, lon1, lat2, lon2):
    R = 6371  # Earth's radius in kilometers
    lat1, lon1, lat2, lon2 = map(radians, [lat1, lon1, lat2, lon2])
    dlat = lat2 - lat1
    dlon = lon2 - lon1
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * atan2(sqrt(a), sqrt(1-a))
    return R * c
```

## Search Process Flow

1. **Get Location Query**
   - User provides a location name and radius (default 10km)
   - System calls Nominatim API to convert location to coordinates

2. **Initial Filter**
   - Convert search radius to approximate degrees
   - Filter challenges within a rectangular bounding box
   ```python
   radius_deg = float(radius_km) / 111.32  # Approximate conversion
   challenges = challenges.filter(
       latitude__range=(lat - radius_deg, lat + radius_deg),
       longitude__range=(lon - radius_deg, lon + radius_deg)
   )
   ```

3. **Precise Distance Filter**
   - Calculate exact distance using Haversine formula
   - Filter challenges within exact radius
   ```python
   challenges = [
       challenge for challenge in challenges
       if calculate_distance(lat, lon, challenge.latitude, challenge.longitude) <= float(radius_km)
   ]
   ```

## Important Notes

1. **API Usage**
   - Free to use but requires proper attribution
   - Includes User-Agent header as required by Nominatim
   - Has rate limiting (not implemented in code)

2. **Error Handling**
   - Returns None for failed geocoding
   - Validates radius input
   - Handles missing coordinates gracefully

3. **Performance Considerations**
   - Uses initial bounding box filter for efficiency
   - Performs exact distance calculation only on pre-filtered results

This implementation provides an efficient way to search for nearby challenges while respecting the Nominatim usage policy and handling geographic calculations accurately.

</details>

<details>
<summary><strong><big>The unit test that I have implemented for Cmpe 352</big></strong></summary>
      
## Search Challenges Test Documentation

## Overview
This test file implements comprehensive unit and integration tests for the `search_challenges` view in the GenFit Django application. The tests verify the functionality of challenge filtering based on various criteria.

## Test Setup
The test suite (`SearchChallengesAPITest`) sets up:

1. **Time References**
   - Current time (`now`)
   - Past time (10 days ago)
   - Future time (10 days ahead)

2. **Test Users**
   - A coach user (user_type="Coach")
   - A regular user (user_type="User")

3. **Sample Challenges**
   - Active challenge (currently running)
   - Past challenge (already ended)
   - Test participation data

## Test Cases

### Authentication
- `test_requires_authentication`
  - Verifies that unauthenticated users cannot access the search endpoint
  - Expects 401 or 403 response status

### Activity Status Filtering
- `test_filter_active_true_returns_only_current`
  - Tests filtering for currently active challenges
  - Verifies that only ongoing challenges are returned

- `test_filter_active_false_returns_past_and_future`
  - Tests filtering for inactive challenges
  - Ensures past challenges are included in results

### User Participation Filtering
- `test_filter_user_participating_true`
  - Verifies filtering for challenges the user is participating in
  - Checks that only joined challenges are returned

- `test_filter_user_participating_false`
  - Tests filtering for challenges the user is not participating in
  - Ensures joined challenges are excluded

### Age Range Filtering
- `test_age_range_filter`
  - Tests age restriction filtering with three test cases:
    1. Age within range (15-25)
    2. Age too high (21-30)
    3. Age too low (10-19)
  - Verifies correct filtering for a 20-year-old user

### Location-based Filtering
- `test_location_radius_filter`
  - Tests geographical proximity filtering
  - Uses mocked geocoding (41.0, 29.0 coordinates)
  - Verifies challenges within 5km radius are included
  - Confirms far-away challenges are excluded

### Error Handling
- `test_invalid_radius_returns_400`
  - Tests error handling for invalid radius parameter
  - Expects 400 Bad Request response for non-numeric radius

## Testing Methodology
- Uses Django's APITestCase
- Implements mock for geocoding service
- Follows AAA (Arrange-Act-Assert) pattern
- Uses helper method `_get` for DRY principle
- Proper test isolation through setUp method

This test suite ensures the robustness of the challenge search functionality, covering all major filtering options and edge cases.
    
</details>

## Cmpe 352 Weekly Efforts

<!-- =======================  WEEK 1  ======================= -->
<details>
  <summary>Week 1 (13/02/25 - 20/02/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Learning Markdown|Learned Markdown and created a Markdown introduction page.|2 hours|Research| [#5](https://github.com/bounswe/bounswe2025group2/issues/5)
|Issue reviewing|Reviewed my teammates issues|20 mins|Task| [#17](https://github.com/bounswe/bounswe2025group2/issues/17)
|Meeting1|Attended our first and last face-to-face meeting|1 hour|Task| [Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-1)

#### Attended meetings
- [Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-1)

</details>

<!-- =======================  WEEK 2  ======================= -->
<details>
  <summary>Week 2 (20/02/25 - 27/02/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Learning Git&GitHub|Learned Git&Github and showcased my favorite repo.|1 hour|Research| [#19](https://github.com/bounswe/bounswe2025group2/issues/19)
|Meeting 3&4|Attended to the meetings|2 hours|Task|[Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-3) [Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-4)|

#### Attended meetings
- [Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-3)
- [Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-4)

</details>

<!-- =======================  WEEK 3  ======================= -->
<details>
  <summary>Week 3 (27/02/25 - 06/03/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Profile & Account Requirements|Created the Profile & Account part of our requirements|2 hours|Task|[#30](https://github.com/bounswe/bounswe2025group2/issues/30)
|Meeting 6 & Customer meeting|Attended to the meetings|1 hour|Task| [Meeting 6](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-6) [Customer Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Meeting-1)
|Issue reviewing|Reviewed my teammates issues|20 mins|Task| [#31](https://github.com/bounswe/bounswe2025group2/issues/31) [#42](https://github.com/bounswe/bounswe2025group2/issues/42)

#### Attended meetings
- [Meeting 6](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-6)
- [Customer Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Meeting-1)

</details>

<!-- =======================  WEEK 4  ======================= -->
<details>
  <summary>Week 4 (06/03/25 - 13/03/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Create the class diagrams|We need class diagrams for planning|4 hours|Task|[#56](https://github.com/bounswe/bounswe2025group2/issues/31)|
|Meeting7|Attended the meeting and took the notes for it|1 hour|Task| [Meeting 7](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-7)

#### Attended meetings
- [Meeting 7](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-7) as the note taker

</details>

<!-- =======================  WEEK 5  ======================= -->
<details>
  <summary>Week 5 (13/03/25 - 20/03/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Meeting8|Attended the meeting|1 hour|Task|[Meeting 8](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-8)

#### Attended meetings
- [Meeting 8](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-8)

</details>

<!-- =======================  WEEK 6  ======================= -->
<details>
  <summary>Week 6 (20/03/25 - 27/03/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Meeting 9|Attended the meeting|1 hour|Task|[Meeting 9](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-9)

#### Attended meetings
- [Meeting 9](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-9:-20%E2%80%9003%E2%80%902025)

</details>

<!-- =======================  WEEK 7  ======================= -->
<details>
  <summary>Week 7 (27/03/25 - 03/04/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Issue reviewing|Reviewed my teammates issues|20 mins|Task| [#70](https://github.com/bounswe/bounswe2025group2/issues/70) [#72](https://github.com/bounswe/bounswe2025group2/issues/72)


</details>

<!-- =======================  WEEK 8  ======================= -->
<details>
  <summary>Week 8 (03/04/25 - 10/04/25)</summary>

**Ramadan Break — No work logged**

</details>

<!-- =======================  WEEK 9  ======================= -->
<details>
  <summary>Week 9 (10/04/25 - 17/04/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Weekly effort|Created the weekly effort table for myself|2 hours|Task|[#65](https://github.com/bounswe/bounswe2025group2/issues/65)|
|Meeting 11|Attended the meeting|1 hour|Task|[Meeting 11]((https://github.com/bounswe/bounswe2025group2/wiki/Meeting-11:-11%E2%80%9004%E2%80%902025))
|Backend Meeting 1|Attended the meeting and took the notes for it|1 hour|Task|[Backend Team Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1)


#### Attended meetings
- [Meeting 11](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-11:-11%E2%80%9004%E2%80%902025)
- [Backend Team Meeting 1](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1) as the note taker

</details>

<!-- =======================  WEEK 10  ======================= -->
<details>
  <summary>Week 10 (19/04/25 - 26/04/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Meeting 12|Attended the meeting|1 hour|Task|[Meeting 12](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-12:-19%E2%80%9004%E2%80%902025)
|Backend Meeting 2|Attended the back end meeting|1 hour|Task|[Backend Team Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-1)
|ER Diagram|Created the ER diagram and PostgreSQL initial draft based on class diagram|2 hours|Task|[#111](https://github.com/bounswe/bounswe2025group2/issues/111)
|Learning Backend&Django|Started a tutorial about Backend&Django, will finish the tutorial in the following weeks|2 hours|Learning|[#143](https://github.com/bounswe/bounswe2025group2/issues/143)
|Implementing the API for Goals|We implemented the goals part of our backend with [@berkaybgk](https://github.com/bounswe/bounswe2025group2/wiki/Berkay-Buğra-Gök)|4 hours|Feature|[#145](https://github.com/bounswe/bounswe2025group2/issues/145)
|PR Review: Profile backend implementation|Did my first PR review and merged it successfully, yey!|2 hours|Review|[PR 153](https://github.com/bounswe/bounswe2025group2/pull/153)


#### Attended meetings
- [Meeting 12](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-12:-19%E2%80%9004%E2%80%902025)
- [Backend Team Meeting 2](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-2)

</details>

<!-- =======================  WEEK 11  ======================= -->
<details>
  <summary>Week 11 (26/04/25 - 03/05/25)</summary>

| Task | Description | Duration | Type of Work | Issues/Links |
|------|-------------|----------|--------------|--------------|
|Meeting 13|Attended the meeting|1 hour|Task|[Meeting 13](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-13)
|Backend Meeting 3|Attended the back end meeting|1 hour|Task|[Backend Team Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-3)
|Learning Backend&Django|Finished watching the tutorial about Backend&Django|2 hours|Learning|[#143](https://github.com/bounswe/bounswe2025group2/issues/143)
|Forum and thread model implementation for forum|We divided the forum backend models into 3 parts and I implemented the forum and thread models|5 hours|Feature|[#167](https://github.com/bounswe/bounswe2025group2/issues/167), [PR 171](https://github.com/bounswe/bounswe2025group2/pull/171)
|Backend Forum implementation|After dividing the forum task, we merged our code and tested all the features|7 hours|Feature|[#165](https://github.com/bounswe/bounswe2025group2/issues/165), [PR 168](https://github.com/bounswe/bounswe2025group2/pull/168)
|Issue&PR Review|Reviewed the backend related issue and merged the related PR|20 minutes|Task|[#169](https://github.com/bounswe/bounswe2025group2/issues/169), [PR 172](https://github.com/bounswe/bounswe2025group2/pull/172)


#### Attended meetings
- [Meeting 13](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-13)
- [Backend Team Meeting 3](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-3)

</details>

<details>  
  <summary>Week 12 (03/05/25 - 10/05/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
|Attended Back end meeting 4 | Attended the meeting | 45 minutes | Task | [Back-end Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-4) 
|Attended Meeting 14 | Attended the meeting | 1 hour | Task | [Meeting 14](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-14:-06%E2%80%9005%E2%80%902025)
|Learn and implement unit testing| We have to implement a unit test per person | 3 hours | Task | [#197](https://github.com/bounswe/bounswe2025group2/issues/197)
|Backend Interactive Search Directory Implementation | Implemented the filtering apis, wrote my unit test and used Nominatim geocoding service from OpenStreetMap as an external api | 7 hours | Feature | [#200](https://github.com/bounswe/bounswe2025group2/issues/200), [PR 227](https://github.com/bounswe/bounswe2025group2/pull/227)
|Issue&PR Review|Reviewed the backend related issues and merged the related PR|20 minutes|Task|[#192](https://github.com/bounswe/bounswe2025group2/issues/192), [#198](https://github.com/bounswe/bounswe2025group2/issues/198), [PR 217](https://github.com/bounswe/bounswe2025group2/pull/217)

#### Attended meetings

- [Meeting 14](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-14:-06%E2%80%9005%E2%80%902025)
- [Back-end Meeting 4](https://github.com/bounswe/bounswe2025group2/wiki/BackEnd-Meeting-4)

</details>

<details>  
  <summary>Week 13 (10/05/25 - 17/05/25)</summary>  

| Task  | Description | Duration  | Type of Work  | Issues |
|-------|------------|-----------|--------------|--------|
|Attended Meeting 15 | Attended the meeting | 1 hour | Task | [Meeting 15](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-15-Notes)
|Update class diagram| Our initial class diagram is outdated, so we need a newer version for the submission | 2 hours | Task | [#256](https://github.com/bounswe/bounswe2025group2/issues/256)
|Notification system update| We need to update our notification system to include chat, goal and challenge notifications | 2 hours | Feature| [#255](https://github.com/bounswe/bounswe2025group2/issues/255), [PR 279](https://github.com/bounswe/bounswe2025group2/pull/279)
|Issue&PR Review|Reviewed the backend related issues and merged the related PR|20 minutes|Task| [#228](https://github.com/bounswe/bounswe2025group2/issues/228), [PR 237](https://github.com/bounswe/bounswe2025group2/pull/237)

#### Attended meetings

- [Meeting 15](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-15-Notes)

</details>  
 
