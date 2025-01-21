# Handling Posts: Creation, Editing, and Removal Guide
---

## 1. Introduction
---
This section of the documentation delves into the functionalities associated with posts and comments within the application. It offers comprehensive guides on how users can create, edit, and delete posts and comments. Additionally, the system includes features to like and unlike posts. The frontend interface is powered by React and Android Studio, seamlessly interacting with backend services developed in Node.js.
---

## 2. Creating a Post
### 2.1 Accessing the Post Generator Form
- Navigate to the "Feed" page from the home page after logging in.

### 2.2 Filling Out the Form
- Enter the content and optionally upload an image in the respective fields.
![צילום מסך 2025-01-21 184910](https://github.com/user-attachments/assets/5563f16d-0729-4574-af4b-1a3c94f21aff)
![צילום מסך 2025-01-21 185228](https://github.com/user-attachments/assets/29588130-88b9-46a5-b9ce-dd1d6b725e5d)
### 2.3 Submitting the Post
- Click the "Post" or "plus button" to publish your post. This action sends a request to the Node.js server, which then stores the post in MongoDB.
- to show your posts move the profile page in android click on the menu button in the left bottom corner.
- Note: If you try to upload a URL from the blacklist, it will be blocked.
---
