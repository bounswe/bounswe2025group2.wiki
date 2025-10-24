
# **Diagram:**
<img width="1000" alt="Screenshot 2025-10-24 at 13 47 46" src="https://github.com/bounswe/bounswe2025group2/blob/main/archive/wiki_resources/use_case_images/Use%20Case%20Diagram%20%E2%80%94%20Interactive%20Directory.png" />

# Legend — Use Case Diagram: Interactive Directory

## **Actors**
- **User**  
  Regular platform user who searches, filters, bookmarks and accesses challenges and directory results.

- **Coach**  
  A user role that can also create and bookmark challenges and use the directory features.

- **System**  
  The application backend that prepares and returns search results, applies filters, and renders bookmarked items.

## **User Actions**

### **Search Content**
The user enters a query to find mentors, challenges, or forum discussions.  
*Includes:* Advanced Search.

### **Advanced Search**
Refining search results with multiple filters (age group, location, sport type, etc.).  
*Extends:* Apply Filters.

### **Apply Filters**
Narrow results by criteria such as age group, location, and sport type.

### **Filter Search Results**
Apply the selected filters to the search to get refined results.

### **View Search Results**
Display the list of matching mentors, challenges, or threads returned by the System.

### **Bookmark Challenges**
Save a challenge to the user's bookmarks for later access.

### **Access Bookmarks Page**
Open the bookmarked challenges page to view and manage saved items.

### **Contact / Connect**
Send connection requests or messages to a listed mentor or coach from the directory.

## **Administrator / System Actions**

### **System -> View Search Results**
The system compiles, sorts and returns search results to the frontend.

### **Moderation (implicit)**
Admins may review reported directory entries or manage searchable listings (not shown as a separate use case).

---

**Notes:**  
- “Search Content” and “Advanced Search” are the primary entry points; filtering and bookmarking are common follow-on actions.  
- Directory must enforce privacy and eligibility filters (age/location) before presenting results.

