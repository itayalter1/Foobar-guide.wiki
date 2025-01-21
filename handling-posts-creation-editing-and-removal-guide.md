# Handling Posts: Creation, Editing, and Removal Guide
---

## 1. Introduction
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

## 3. Editing a Post
### 3.1 Locating the Post

- Go to your profile where your posts are listed. Click on the "3-dots" button on the top right of the post, then select "Edit" to enter edit mode.

![צילום מסך 2025-01-21 190000](https://github.com/user-attachments/assets/2d4028b2-a0e8-4781-8db8-1d30ee70119c)
![צילום מסך 2025-01-21 190020](https://github.com/user-attachments/assets/77dd3eb3-8fd7-4ea4-bbbd-39347cd29358)
### 3.2 Modifying the Post

- Make the desired changes to the post's content or image.
![צילום מסך 2025-01-21 190304](https://github.com/user-attachments/assets/d875a078-85cd-4f2a-b952-30df1d3f90c3)
![צילום מסך 2025-01-21 190238](https://github.com/user-attachments/assets/2373a3d4-cb29-4c4b-bad1-e9d6b786fbed)
### 3.3 Saving Changes

- Click the "Save" or "save button" to update the post. This updates the data in MongoDB through the backend API.
![צילום מסך 2025-01-21 190449](https://github.com/user-attachments/assets/3d1c2cd7-bc32-4a6f-88cd-f890eb88ed26)
![צילום מסך 2025-01-21 190504](https://github.com/user-attachments/assets/c7b1f9b7-11e7-453a-a1e0-8524949a24c1)

## 4. Removing a Post
### 4.1 Locating the Post
- Go to your profile page where your posts are listed.
![צילום מסך 2025-01-21 193617](https://github.com/user-attachments/assets/5b622b9a-6816-4c00-b77c-02d63b2c8134)
![צילום מסך 2025-01-21 193642](https://github.com/user-attachments/assets/b2215a3c-030d-491d-9b33-8dd6c7616bcf)

### 4.2 Deleting the Post
- Click on the "3-dots" button on the top right of the post, then select "Delete". The post will be deleted and permanently removed from the database.
![צילום מסך 2025-01-21 193759](https://github.com/user-attachments/assets/6621727e-0271-417a-995a-0db76b93faaa)
![צילום מסך 2025-01-21 193816](https://github.com/user-attachments/assets/f4d7acd2-724e-4f1e-bfb0-8a7ca60fb07d)

## 5. Additional Features
Similar to post management, we support uploading, editing, and deleting comments. Additionally, we offer a system for liking and unliking posts.

![צילום מסך 2025-01-21 194126](https://github.com/user-attachments/assets/6215e09e-f960-453e-8f55-94532ccb56ca)
![צילום מסך 2025-01-21 194150](https://github.com/user-attachments/assets/1433dd0f-bdbd-41dc-a1f9-10129b98c65f)
