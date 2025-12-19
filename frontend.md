# 🎨 Frontend Documentation

## Self-Study Tracker Application

---

## 1️⃣ Purpose of the Frontend

The frontend provides a **simple, distraction-free user interface** that allows users to:

* Define what they want to study
* Convert learning resources into daily tasks
* Track daily progress and overall completion
* Stay consistent with minimal friction

The UI is designed for **personal and small-group use**, prioritizing clarity over aesthetics.

---

## 2️⃣ Design Principles

* **Minimal UI** – no clutter, no unnecessary pages
* **Low learning curve** – anyone can use it without instructions
* **Form-driven interaction** – users input once, system handles logic
* **Task-oriented views** – focus on *today’s work*
* **No authentication (v1)** – trust-based personal usage

---

## 3️⃣ Frontend Technology Stack

| Layer            | Technology              |
| ---------------- | ----------------------- |
| Structure        | HTML5                   |
| Styling          | CSS3                    |
| Logic            | Vanilla JavaScript      |
| API Calls        | Fetch API               |
| Icons (optional) | Font Awesome            |
| Charts           | CSS-based progress bars |

---

## 4️⃣ Frontend Pages & Sections Overview

The frontend consists of **four primary pages**:

1. **Home / Dashboard**
2. **Add Subject & Source Page**
3. **Subject Overview Page**
4. **Progress & Statistics Page**

Each page is described in detail below.

---

# 🏠 1. Home / Dashboard Page

### Purpose

Acts as the **default landing page** and shows what the user needs to study **today**.

---

## Sections on Dashboard

### 1.1 Header Section

Displays application title and date.

**Elements:**

* App Name
* Today’s Date

---

### 1.2 Today’s Tasks Section (CORE SECTION)

Displays all tasks assigned for the current day, grouped by subject.

**Structure:**

```text
Subject Name
  ☐ Source Title – Video X
  ☐ Source Title – Video Y
```

**Features:**

* Checkbox to mark task as completed
* Task updates immediately on interaction
* Completed tasks are visually distinguished (strike-through or faded)

---

### 1.3 Daily Completion Message

Displayed **only when all today’s tasks are completed**.

**Example Messages:**

* “🎉 All tasks for today are completed!”
* “🔥 Great job! See you tomorrow.”

---

### 1.4 Quick Progress Summary

Shows overall progress at a glance.

**Elements:**

* Overall completion percentage
* Progress bar
* Total completed vs total tasks

---

# ➕ 2. Add Subject & Source Page

### Purpose

Allows users to **configure what they want to learn**.

This page is used occasionally, not daily.

---

## Sections on Add Source Page

### 2.1 Subject Selection Section

**Elements:**

* Dropdown of existing subjects
* Button to add a new subject

**Add New Subject Fields:**

```text
Subject Name (required)
Description (optional)
```

---

### 2.2 Source Type Selection

Allows the user to choose the type of learning resource.

**Options:**

* Playlist
* Single Video

Selection dynamically controls form behavior.

---

### 2.3 Source Details Form

#### Common Fields (Always Visible)

```text
Title (required)
YouTube URL (required)
Target Duration in Days (required)
```

---

#### Conditional Fields

**If Playlist selected:**

```text
Total Number of Videos (required)
```

**If Single Video selected:**

```text
Total Number of Videos = 1 (auto-filled, hidden)
Target Duration defaults to 1 day
```

---

### 2.4 Submit Section

**Elements:**

* Submit button
* Success / error message area

---

### Validation Rules (Frontend)

* Empty fields not allowed
* Duration must be ≥ 1
* Playlist video count must be ≥ 1
* URL must resemble a valid YouTube link

---

# 📚 3. Subject Overview Page

### Purpose

Provides a **subject-wise breakdown** of learning progress.

---

## Sections on Subject Overview Page

### 3.1 Subject List

Displays all subjects added by the user.

**Each subject card shows:**

* Subject name
* Completion percentage
* Progress bar

---

### 3.2 Learning Sources under Subject

When a subject is selected, show its sources.

**For each source:**

* Title
* Type (Playlist / Single Video)
* Progress percentage
* Completed videos / Total videos

---

### 3.3 Source Completion Message

Displayed when a source is fully completed.

**Example:**

* “🏆 Playlist completed!”
* “✅ Single video completed!”

---

# 📊 4. Progress & Statistics Page

### Purpose

Provides **motivation and insight** into learning behavior.

---

## Sections on Progress Page

### 4.1 Overall Statistics

**Displays:**

* Total videos completed
* Total videos remaining
* Overall completion percentage

---

### 4.2 Subject-wise Progress

Visual breakdown of progress per subject.

**Elements:**

* Subject name
* Progress bar
* Percentage completed

---

### 4.3 Streak Information (Optional v1.1)

**Displays:**

* Current streak (days studied continuously)
* Longest streak

---

# 🔁 Frontend–Backend Interaction

### API Interaction Pattern

* All data fetched via REST APIs
* JSON used for data exchange
* Frontend remains stateless

**Common API Actions:**

* Fetch today’s tasks
* Mark task as completed
* Add subject
* Add learning source
* Fetch progress statistics

---

# 🎯 User Interaction Flow (Frontend)

```text
User opens dashboard
→ Views today’s tasks
→ Marks tasks as completed
→ Sees completion message
→ Occasionally adds new subjects or sources
→ Checks progress page for motivation
```

---

# 🚫 What the Frontend Will NOT Handle

* No authentication or user management
* No complex animations
* No real-time notifications
* No YouTube API integration

---

# 🔮 Future UI Enhancements (Optional)

* Dark mode
* Calendar-based task view
* Mobile-responsive layout
* Reminder banners

---

## ✅ Summary

The frontend of the Self-Study Tracker is designed to be:

* **Simple**
* **Focused**
* **Purpose-driven**

It complements the backend by providing an intuitive way to interact with structured learning data, without overwhelming the user.

---