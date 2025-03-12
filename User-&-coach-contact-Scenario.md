
# 📌 User Scenario: User & Coach Contact Process

<img src="https://github.com/user-attachments/assets/9faae218-8951-4641-9c49-5c19ddfcc38d" alt="Ali and Emre on the football field" width="400" height="300">

---

## 👤 User Persona
**Name:** Ali  
**Age:** 15  
**Background:** Ali is a high school student in İstanbul who loves football but struggles with consistency. His parents encourage him to stay active and limit screen time. He’s joined the platform to find a football program.  
**Goals:** Connect with a mentor for guidance, improve his football skills, and stay motivated.  

---

## 👤 Coach Persona
**Name:** Emre Ak  
**Age:** 32  
**Background:** Emre is a former professional soccer player turned mentor in İstanbul. With a Level 2 Coaching Certification and experience at community centers, he’s passionate about guiding young athletes in training, motivation, and career advice. He’s just registered as a mentor on the platform.  
**Goals:** Support youth like Ali, share his expertise, and foster a positive sports environment.  

---

## 🚀 Scenario Flow

### Step 1: Exploring the Platform
- Ali logs into the Youth Sports and Fitness Club platform after setting up his profile (Location: İstanbul, Preferred Sports: Football, Goal: Increase stamina and speed).  
- He navigates to the “Connect with Coaches” section, eager to find a mentor who can help him level up his football game.  

---

### Step 2: Finding a Coach
- The platform’s interactive directory suggests mentors based on Ali’s age (15), location (İstanbul), and preferred sport (Football).  
- Ali filters for “Football Coaches” and finds Emre Ak’s profile: “Former pro soccer player, Level 2 certified, focused on youth development.” Emre’s page features a photo from his playing days and a note about free weekend clinics.  
- Ali clicks “Request Contact” and sends a message:  
  > “Hi Emre, I’m Ali, 15, from İstanbul. I love football and want to get faster. Can you help me?”

---

### Step 3: Coach Response
- Emre, now approved as a mentor with dashboard access, receives a notification about Ali’s request.  
- He reviews Ali’s profile—age, goals, and sport—and responds promptly:  
  > “Hey Ali! I’d love to help you boost your speed. I run a free football clinic in İstanbul every Sunday. Want to join? I’ll also send you some drills to start with.”  
- Ali sees Emre’s reply in his platform inbox and gets excited—Sunday’s wide open for him.

---

### Step 4: Building the Connection
- Ali replies:  
  > “Thanks, Emre! I’ll be there Sunday. Can you send those drills?”  
- Emre uploads a simple text file with drills (e.g., agility ladder exercises, short sprints) to their secure chat, which Ali downloads.  
- They confirm the clinic meetup, and Emre adds Ali to his “Mentee List” for ongoing mentorship. Ali joins Emre’s virtual fitness challenge: “Speed Starters,” tracking his progress and aiming for a spot on the leaderboard.

---

## 📋 Requirements  

### **1.1. Account and Profile**  
1.1.1.1. Ali shall be able to create an account with a unique username, email, and password.  
1.1.1.5. Ali’s profile shall include his username, profile picture, and a short bio.  
1.1.1.7. Ali shall be able to set his preferred sports (Football) and fitness goals (Increase stamina and speed).  
1.1.1.9. Ali’s profile visibility shall be set to private by default, visible only to mentors and friends.  

### **1.1.2. Login and Registration**  
1.1.2.1. Ali shall be able to log in using his registered credentials.  
1.1.2.6. Ali’s password shall meet the security criteria (at least 8 characters, alphanumeric).  

### **1.1.3. Forum Requirements**  
1.1.3.12. Emre’s profile shall display a verified badge, indicating his status as a certified coach.  

### **1.1.4. Goals & Rewards Requirements**  
1.1.4.1. Ali shall be able to set a fitness goal (Increase stamina and speed).  
1.1.4.6. Emre, as a mentor, shall be able to set goals for Ali and track his progress.  

### **1.2.1. Account and Profile**  
1.2.1.1. The system shall verify Emre’s Level 2 Coaching Certification and background check before approving him as a mentor.  

### **1.2.3. Search and Interactive Directory**  
1.2.3.1. The system shall allow Ali to search for mentors based on location (İstanbul), age group (15), and sport (Football).  
1.2.3.3. The system shall filter mentor profiles by age group, location, and sport type.  
1.2.3.6. The system shall display verified coaches like Emre in the directory.  

### **1.2.4. Challenges and Leaderboards**  
1.2.4.1. The system shall allow Emre to create a virtual fitness challenge (“Speed Starters”).  
1.2.4.3. The system shall automatically track Ali’s progress in the challenge.  
1.2.4.6. The system shall maintain a leaderboard for the “Speed Starters” challenge.  

### **1.2.5. Notifications Requirements**  
1.2.5.1. The system shall notify Emre when Ali sends a contact request.  
1.2.5.4. The system shall notify Ali when Emre replies to his message.  
1.2.5.7. The system shall notify Ali when Emre sets a new goal for him.  

### **2.5. Privacy and Data Related**  
2.5.1. All chat interactions between Ali and Emre shall be encrypted and stored securely.  
2.5.4. The platform shall require guardian consent for Ali’s account, as he is under 13.  
2.5.5. The platform shall ensure no personal contact details (e.g., phone numbers) are exchanged between Ali and Emre.  


---

## 💡 Notes & Possible Edge Cases
- **Safety Measures:** Ali is underage, so chats are monitored by the platform. No personal contact information is exchanged, ensuring compliance with the code of conduct.  
- **Coach Availability:** If Emre is unavailable, Ali sees other İstanbul-based football mentors as backup options.  
- **No Response:** If Emre doesn’t reply within 48 hours, Ali is notified to explore other mentor options.  
- **Motivation Boost:** Ali earns a “Mentor Match” badge when the connection is established, which appears on his profile to reinforce his engagement.  
- **Mentor Verification:** Emre’s profile appears only after his ID, Level 2 certification, and background check are verified by the admin, ensuring Ali interacts with a trusted coach.

─────────────────────────────────────────────  
This integration ensures that the entire process—from Ali logging onto the platform to establishing a secure mentor–mentee connection and enrolling in challenges—is clearly defined and testable through specific acceptance criteria.