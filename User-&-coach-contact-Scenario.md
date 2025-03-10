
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

## ✅ Acceptance Criteria

1. Platform Login & Navigation  
 • Ali must be able to log in successfully and see his personalized profile.  
 • When navigating to “Connect with Coaches,” the directory must correctly filter and display mentor profiles based on location (İstanbul), age (15), and preferred sport (Football).

2. Mentor Discovery & Request Initiation  
 • The filtered directory displays Emre Ak’s profile with all relevant details (photo, certification, background, and free clinic note).  
 • When Ali clicks “Request Contact” and sends his message, the system must log and deliver the message to Emre.

3. Mentor Notification & Response  
 • Emre receives a notification for new contact requests without excessive delay.  
 • Emre’s reply—including any attachments such as the text file with drills—should be delivered reliably to Ali’s inbox.

4. Secure Communication & Safety Measures  
 • All chat interactions are monitored as per platform safety guidelines to protect underage users.  
 • The system must ensure that no personal contact details (e.g., phone numbers) are exchanged.

5. Mentor–Mentee Connection Establishment  
 • Following the message exchange, when a mentorship is confirmed, the system records the connection in both accounts (by adding Ali to Emre’s “Mentee List”).  
 • Ali is automatically enrolled in Emre’s “Speed Starters” challenge and his progress appears on the leaderboard.

6. Handling Edge Cases  
 • If Emre does not reply within 48 hours, the system notifies Ali and suggests alternative coaches.  
 • In scenarios where Emre is marked as unavailable, similar mentors should be displayed as backup options.  
 • Upon successfully establishing the connection, Ali earns a “Mentor Match” badge that appears on his profile.

---

## 💡 Notes & Possible Edge Cases
- **Safety Measures:** Ali is underage, so chats are monitored by the platform. No personal contact information is exchanged, ensuring compliance with the code of conduct.  
- **Coach Availability:** If Emre is unavailable, Ali sees other İstanbul-based football mentors as backup options.  
- **No Response:** If Emre doesn’t reply within 48 hours, Ali is notified to explore other mentor options.  
- **Motivation Boost:** Ali earns a “Mentor Match” badge when the connection is established, which appears on his profile to reinforce his engagement.  
- **Mentor Verification:** Emre’s profile appears only after his ID, Level 2 certification, and background check are verified by the admin, ensuring Ali interacts with a trusted coach.

─────────────────────────────────────────────  
This integration ensures that the entire process—from Ali logging onto the platform to establishing a secure mentor–mentee connection and enrolling in challenges—is clearly defined and testable through specific acceptance criteria.